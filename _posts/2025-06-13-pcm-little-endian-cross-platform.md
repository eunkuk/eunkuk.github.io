---
title: "PCM 오디오가 무음으로 재생됐다 — Little-Endian과 Big-Endian"
date: 2025-06-13 22:00:00 +0900
categories: [Backend]
tags: [java, javascript, react-native, pcm, audio, endianness, little-endian, base64, android, retrospective]
description: "Android 네이티브 모듈에서 PCM 오디오를 Base64로 JS에 넘겼는데 무음. JS는 Little-Endian으로 읽도록 지정했는데, Java ByteBuffer는 기본값인 Big-Endian으로 썼기 때문이었다. Endianness란 무엇이고 왜 중요한지 정리한다."
---

## 1. 상황: Android → JS로 PCM 오디오 전달

React Native 앱에서 음성 녹음 기능을 만들고 있었다. 구조는 이렇다.

1. Android 네이티브 모듈(Java)에서 `AudioRecord`로 마이크 입력을 받는다.
2. VAD(Voice Activity Detection)를 거쳐 음성 구간만 `float[]`로 추출한다.
3. `float[]`를 `ByteBuffer`에 담고, Base64로 인코딩해서 JS로 넘긴다.
4. JS에서 Base64를 디코딩하고, `DataView`로 float 배열을 복원해서 재생한다.

```
AudioRecord → VAD → float[] → ByteBuffer → Base64 → JS → DataView → 재생
```

JS에서 디코딩까지는 정상이었다. 바이트 배열의 길이도 맞고, Base64 문자열도 비어있지 않았다. 그런데 **재생하면 무음**이었다.

데이터는 분명히 있는데, 소리가 안 났다.

---

## 2. Endianness란

멀티바이트 데이터를 메모리에 저장할 때, 바이트를 **어떤 순서로** 배치하느냐의 문제다.

- **Little-Endian**: 낮은 바이트(LSB)를 앞(낮은 주소)에 저장한다.
- **Big-Endian**: 높은 바이트(MSB)를 앞(낮은 주소)에 저장한다.

예를 들어 `0x12345678`을 4바이트로 저장하면:

```
Little-Endian: 78 56 34 12
Big-Endian:    12 34 56 78
```

같은 값인데 바이트 순서가 정반대다.

### 누가 뭘 쓰나

| 환경 | Endianness |
|------|-----------|
| x86 / ARM (대부분의 디바이스) | Little-Endian |
| 네트워크 바이트 순서 (TCP/IP) | Big-Endian |
| Java `ByteBuffer` 기본값 | **Big-Endian** |
| JS `DataView` | 인자 생략 시 **Big-Endian** (`littleEndian` 인자로 지정) |
| JS `TypedArray` (`Float32Array` 등) | 플랫폼 의존 (대부분 **Little-Endian**) |

Java `ByteBuffer`는 네트워크 바이트 순서를 따른다. JS는 조금 복잡하다. `TypedArray`는 실행 환경(거의 대부분 x86/ARM)의 바이트 순서를 따르지만, `DataView`는 명세상 기본값이 Big-Endian이고 `getFloat32(offset, true)`처럼 인자로 Little-Endian을 지정해야 한다. 결국 어느 쪽이든 양쪽 순서를 명시적으로 맞추는 게 핵심이다.

---

## 3. 원인: ByteBuffer vs DataView

Java 쪽 코드다.

```java
ByteBuffer byteBuffer = ByteBuffer.allocate(floatBuffer.length * 4);
// order 미지정 → 기본값 BIG_ENDIAN
for (float value : floatBuffer) {
    byteBuffer.putFloat(value);
}
String base64 = Base64.encodeToString(byteBuffer.array(), Base64.NO_WRAP);
```

`ByteBuffer.allocate()`의 기본 바이트 순서는 `BIG_ENDIAN`이다. `order()`를 호출하지 않으면 float 값이 Big-Endian으로 쓰인다.

JS 쪽에서는 이렇게 읽는다.

```javascript
const bytes = Uint8Array.from(atob(base64), c => c.charCodeAt(0));
const dataView = new DataView(bytes.buffer);

for (let i = 0; i < bytes.length; i += 4) {
    const sample = dataView.getFloat32(i, true); // true = Little-Endian
}
```

`getFloat32`의 두 번째 인자 `true`는 Little-Endian으로 읽겠다는 뜻이다.

JS 쪽은 Little-Endian으로 읽도록 지정해 두었는데, Java는 `order()`를 빠뜨려 기본값인 Big-Endian으로 썼다. Java가 Big-Endian으로 쓰고, JS가 Little-Endian으로 읽으면 float 값이 완전히 다른 값이 된다.

### 무음이 되는 이유

float `0.5`의 IEEE 754 표현은 `3F000000`이다.

```
Big-Endian 저장:    3F 00 00 00
Little-Endian 읽기: 00 00 00 3F → 0x0000003F → 약 8.8e-44
```

`0.5`가 `0.000000000000000000000000000000000000000000088`이 된다. 오디오 샘플 범위(-1.0 ~ 1.0)에서 이 값은 사실상 **0**이다.

다만 모든 float이 이렇게 되는 건 아니다. 뒤집으면 원래의 최하위 바이트가 지수 쪽으로 간다. 그 바이트가 `00`처럼 작은 값이면 지수가 작아져 극미한 값이 되고, 크면 거대한 값이나 Inf/NaN이 된다. 무음에 가깝게 들렸다는 건, 샘플이 int16 PCM을 32768로 나눠 만든 float처럼 가수 하위 비트가 비어 있는 값이었을 가능성이 크다. 가수 비트가 꽉 찬 일반 float이었다면 뒤집힌 값에 거대한 값이나 Inf/NaN이 섞여 무음보다는 잡음이 나기 쉽다.

이번 경우는 데이터가 없는 게 아니라, 바이트 순서가 뒤집혀서 샘플 값이 0 근처로 무너진 것이다.

### 같은 코드에서 WAV는 왜 됐나

같은 네이티브 모듈에 WAV 파일을 만드는 함수도 있었는데, 그쪽은 정상이었다. 이유는 간단했다. WAV 헤더와 PCM 데이터를 `writeShort`로 직접 바이트를 조합하면서 LSB부터 썼기 때문에 이미 Little-Endian이었다.

```java
// writeShort는 수동으로 LSB부터 쓴다
private void writeShort(DataOutputStream out, short value) throws IOException {
    out.write(value & 0xFF);        // 낮은 바이트 먼저
    out.write((value >> 8) & 0xFF); // 높은 바이트 나중에
}
```

`ByteBuffer.putFloat()`을 거치는 경로만 Big-Endian 기본값에 걸린 것이다.

---

## 4. 수정: 한 줄

```java
ByteBuffer byteBuffer = ByteBuffer.allocate(floatBuffer.length * 4);
byteBuffer.order(ByteOrder.LITTLE_ENDIAN); // 이 한 줄 추가
for (float value : floatBuffer) {
    byteBuffer.putFloat(value);
}
String base64 = Base64.encodeToString(byteBuffer.array(), Base64.NO_WRAP);
```

`ByteBuffer`를 할당한 직후에 `order(ByteOrder.LITTLE_ENDIAN)`을 호출하면, `putFloat()`이 Little-Endian으로 바이트를 쓴다. JS에서 `getFloat32(i, true)`로 읽으면 같은 바이트 순서이므로 원래 float 값이 복원된다.

한 줄로 무음이 해결됐다.

---

## 5. 돌아보며

1. **Java `ByteBuffer`의 기본값은 Big-Endian이다.** 바이너리를 다룰 때 `order()`를 항상 명시하자.
2. **JS `DataView`와 `TypedArray`는 기본값이 다르다.** `DataView`는 인자를 생략하면 Big-Endian이라 `getFloat32(i, true)`처럼 명시해야 하고, `TypedArray`는 플랫폼 Endianness(대부분 Little-Endian)를 따른다.
3. **바이너리 데이터를 언어 간 주고받을 때, 양쪽의 바이트 순서를 맞춰야 한다.** 안 맞으면 값이 깨진다.
4. **증상이 "무음"이면 데이터가 없는 것 말고 바이트 순서가 틀렸을 가능성도 의심하자.** 데이터 길이가 정상인데 값이 전부 0에 가깝다면 Endianness는 유력한 후보 중 하나다(샘플 포맷·스케일 불일치 같은 다른 원인도 있고, 바이트 순서가 틀려도 값에 따라 무음 대신 잡음이 날 수 있다).
5. **Base64는 바이트를 문자열로 바꿀 뿐, 바이트 순서와는 무관하다.** Base64 인코딩/디코딩은 바이트 배열을 그대로 보존한다. 순서가 틀린 바이트를 Base64로 감싸봤자 틀린 순서 그대로 전달된다.
