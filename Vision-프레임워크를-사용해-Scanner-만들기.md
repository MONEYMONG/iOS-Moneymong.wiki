<img src="https://github.com/user-attachments/assets/ad322f6c-4cfd-433a-b379-a5e18783ffc1" width=100%>

## 목차
- [들어가며](#들어가며)
  - [문제 및 목표](#문제-및-목표)
- [Vision 프레임워크를 사용해 Scanner 구현](#Vision-프레임워크를-사용해-Scanner-구현)
  - [VNDetectRectanglesRequest](#VNDetectRectanglesRequest)
  - [영수증 인식 및 인식한 사각형 표시](#영수증-인식-및-인식한-사각형-표시)
  - [Vision 좌표계를 iOS 좌표계로 변환](#Vision-좌표계를-iOS-좌표계로-변환)
  - [촬영한 이미지 편집](#촬영한-이미지-편집)
- [마무리](#마무리)

# 들어가며

머니몽은 아이폰 카메라로 촬영한 영수증 사진을 네이버 클라우드의 OCR 모델과 연동해 손쉽게 장부를 작성할 수 있는 서비스를 제공한다.

네이버 클라우드의 OCR 모델은 높은 정확도를 자랑하지만, 정확도를 최대로 활용하려면 사용자는 영수증의 모든 정보가 명확히 보이도록 촬영해야 한다.

<img src="https://github.com/user-attachments/assets/1c3b2d13-f86a-4bbe-bea8-c308b0c2d2fe" width=200>

위 사진과 같이, 사용자가 영수증의 정보를 명확히 인식시키기 위해 카메라에 밀착하여 촬영해야 하는 불편함이 있다. 이러한 문제는 곧 서비스 이용에 불편함을 초래할 가능성이 높다고 판단되었다. 실제로 머니몽의 사용자는 영수증 촬영을 통해 장부를 작성하는 비율 보다 직접 영수증의 정보를 입력해 장부를 작성하는 비율이 높았다.

이 문제를 해결하기 위해 Scanner를 구현하여 **촬영 각도와 거리가 달라지더라도 일관된 결과물을 얻을 수 있도록 개선**하는 것이 목표이다.

## 문제 및 목표

### 문제

- 촬영 결과물에 따라 인식 결과가 달라지는 문제

### 목표

- Scanner를 통해 촬영 각도, 거리가 달라지더라도 일관된 결과물을 얻을 수 있도록하는 것


# Vision 프레임워크를 사용해 Scanner 구현

Scanner를 구현하기 위해선 Vision 프레임워크를 사용해야한다. 

Vision 프레임워크에서는 `VNDocumentCameraViewController`라는 문서 스캔을 위한 인터페이스를 제공한다. 해당 인터페이스를 사용하면 추가적인 구현 없이 손쉽게 Scanner를 구현할 수 있지만, UI를 커스텀할 수 없다는 문제가 있다.

기존 UI를 유지하면서 스캔 기능을 추가하기 위해선 `VNDetectRectanglesRequest`를 사용해 사각형의 영역을 추출 후 추출한 사각형 영역을 통해 촬영한 이미지를 편집하는 방법으로 **Custom Scanner를 구현**해야 한다.

## VNDetectRectanglesRequest

`VNDetectRectanglesRequest`는 신용카드, 명함, 문서, 간판과 같은 사각형 영역을 인지해 `VNRectangleObservation` 객체를 통해 인지한 사각형의 좌표값을 반환한다.

영수증 또한 사각형이기 때문에 `VNDetectRectanglesRequest`를 통해 인식이 가능하다. `VNDetectRectanglesRequest`는 인식률을 높이기 위해 몇가지 속성값을 제공한다.

|속성|설명|범위|기본 값|
|:-:|:-:|:-:|:-:|
|minimumAspectRatio|긴 치수를 기준으로 짧은 치수의 최소 비율|0.0 ~ 1.0|0.5|
|maximumAspectRatio|긴 치수를 기준으로 짧은 치수의 최대 비율|0.0 ~ 1.0|0.5|
|quadratureTolerance|모서리의 각도가 90°에서 벗어날 수 있는 최대 수치|0.0 ~ 45.0|30.0|
|minimumSize|감지할 사각형의 최소 크기|0.0 ~ 1.0|0.2|
|minimumConfidence|허용 가능한 최소 신뢰 수준|0.0 ~ 1.0|0.0|
|maximumObservations|감지할 사각형의 최대 수|0 ~ (0 = 제한 없음)|1|

위 값들을 조정하여 감지할 물체를 제한하거나, 인식률을 조정할 수 있다.

직접 Scanner를 구현해보자!

## 영수증 인식 및 인식한 사각형 표시

첫 번째, 목표는 **영수증 인식** 및 인식한 **영수증의 영역을 화면에 표시**하는 것이다.

```swift
final class DocumentScanner {

  func scanDocument(imageBuffer: CVImageBuffer) async throws -> CGRect? {
    return try await withCheckedThrowingContinuation { continuation in
      let request = VNDetectRectanglesRequest { (request: VNRequest, error: Error?) in
        guard let results = request.results as? [VNRectangleObservation],
              let rectangleObservation = results.first else {
          continuation.resume(returning: nil); return
        }
        
        let rect = rectangleObservation.boundingBox
        continuation.resume(returning: rect)
      }
      
      request.minimumAspectRatio = 0.2
      request.maximumAspectRatio = 1.0
      request.minimumConfidence = 0.8
      
      let handler = VNImageRequestHandler(cvPixelBuffer: pixelBuffer, options: [:])
      do {
        try handler.perform([request])
      } catch {
        continuation.resume(throwing: error)
      }
    }
  }
}
```

위와 같이 `scanDocument(imageBuffer:)` 메서드를 통해 `AVFoundation`으로 부터 `CVImageBuffer`를 받아 인식 요청을 하면 비동기적으로 인식 결과를 리턴받을 수 있다. 

영수증의 경우 정사각형부터 세로가 긴 형태까지 다양하기 때문에 


```swift
request.minimumAspectRatio = 0.2 
request.maximumAspectRatio = 1.0 // 최소 최대 종회비

request.minimumConfidence = 0.8 // 신뢰수준 80% 이상의 결과만
```

종횡비를 다음과 같이 설정했으며, 신뢰수준은 80% 이상만 리턴받도록 하였다.

또한, 클라이언트(`ViewController` 혹은 `View`)에서 간편하게 사용할 수 있도록 클로저를 통해 콜백을 받은 비동기 함수를 `withCheckedThrowingContinuation`으로 랩핑하여 `async/await` 방식으로 사용할 수 있도록 하였다.

인식한 영수증의 좌표값을 화면에 표시하기 위해 `CAShapeLayer`에게 `GCRect`값을 전달한다.

```swift
  //MARK: AVCaptureVideo Delegate
  func captureOutput(_ output: AVCaptureOutput, didOutput sampleBuffer: CMSampleBuffer,from connection: AVCaptureConnection) {
    guard let buffer = CMSampleBufferGetImageBuffer(sampleBuffer) else { return }

    Task {
      guard let scanRect = try await scanner.scanDocument(imageBuffer: buffer) else { return }
      updateMaskLayer(in: scanRect)
    }
  }

  private func updateMaskLayer(in rect: CGRect) {
    maskLayer.isHidden = false
    maskLayer.frame = rect
    maskLayer.cornerRadius = 10
    maskLayer.borderColor = UIColor.systemBlue.cgColor
    maskLayer.borderWidth = 1
    maskLayer.opacity = 1
  }
```

그럼 `DocumentScanner`부터 인식한 영수증의 좌표를 받아 화면에 표시해보면,

<img src="https://github.com/user-attachments/assets/714d9c88-ecac-47c0-aff5-6b56b3ee9edc" width=200>

아무런 변화도 없었다. 이유를 찾기 위해 인식한 결과를 콘솔에 표시해보았다. 

![스크린샷 2025-01-10 오후 4 37 50](https://github.com/user-attachments/assets/cc07600d-5f7b-495d-b5b1-49732e29ce5f)

위와 같이 `nil` 값이 아닌 좌표값이 찍히는 것을 확인할 수 있었다. 하지만, 좌표의 값이 모두 1보다 작은 값이 찍혔다.

때문에 화면에 표시될 수 없었던 것이다. 

Vision 프레임워크의 좌표 범위는 (0, 0)에서 (1, 1)사이에 값으로 표현되고, 익숙한 y값이 위로 갈수록 커지는 좌표 평면에 표시된다.

```swift
Vision 좌표계

  ↑ Y축

(0,1) ──────────────── (1,1)
  │                       │
  │                       │
  │                       │
  │                       │
(0,0) ──────────────── (1,0) → X 축
```

하지만, iOS의 경우 Y축이 반전된 좌표 평면을 사용한다.

```swift
iOS 좌표계

(0,0) ──────────────── (width,0) → X 축
  │                       │
  │                       │
  │                       │
  │                       │
(0,height) ─────────── (width,height)
  
  ↓ Y축
  
```

예시로, 


<img src="https://github.com/user-attachments/assets/1618169d-fb7b-45d2-9632-4f6bc54633d3" width=200>

영수증을 왼쪽 상단에 밀접하게 촬영할 경우 iOS 좌표계 기준으로 왼쪽 상단 모서리의 좌표가 (0, 0)에 근접해야한다.

하지만, 결과값을 좌표 평면에 표시했을 때

<img src="https://github.com/user-attachments/assets/f22e8be6-1309-47b4-a681-068bc019bced" width=400>

위와 같이 (1,0)에 근접해 있는 것을 확인할 수 있다.

즉, 인식한 영역을 표시하기 위해선 Vision 좌표계 -> iOS 좌표계로 변환이 필요하다.

## Vision 좌표계를 iOS 좌표계로 변환

Vision 좌표계 iOS 좌표계의 차이는 Y축이 반전되어 있다는 것이다.

- Vision 좌표계 왼쪽 상단은 (1,0) 
- iOS 좌표계 왼쪽 상단은 (0,0)

또한, Vision 좌표계 0 ~ 1 사이의 값으로 표현된다.

때문에 Y축 반전(X축 대칭 이동)과 사이즈를 아이폰 화면에 맞게 키워야한다.

Y축 반전의 경우 Vision 좌표계 왼쪽 상단인 (1,0)을 iOS 좌표계 왼쪽 상단인 (0,0)으로 옮긴다고 생각하면 쉽다.

- `(visionRect.maxY * (-1) + 1) * superView.height`
    1. 왼쪽 상단의 y좌표인 `visionRect.maxY`에 `-1`를 곱해 Y축 반전(X축 대칭)
    2. Vision 좌표계의 최댓값이 `1`을 더해 양수 영역으로 이동
    3. `superView`의 크기 만큼 곱해 스케일을 조정

위 과정을 거치면, 

<img src="https://github.com/user-attachments/assets/b9bb87b6-cc5c-411e-a434-2910fff066b2" width=400>

위와 같이 iOS 좌표계로 변환이 가능하다

### 코드 

```swift
  private func transformVisionToIOS(_ rectangleObservation: VNRectangleObservation, to previewSize: CGRect) -> CGRect {    
    let visionRect = rectangleObservation.boundingBox
    return CGRect(
      origin: CGPoint(x: CGFloat(visionRect.minX * previewSize.width), y: CGFloat((1 - visionRect.maxY) * previewSize.height)),
      size: CGSize(width: visionRect.width * previewSize.width, height: visionRect.height * previewSize.height)
    )
  }
```

위 함수를 통해 `VNDetectRectanglesRequest`로 부터 전달받은 좌표로 변환 후 표시해주면 된다.

### 결과

<img src="https://github.com/user-attachments/assets/c47d863f-2172-4d69-8db6-46d8e13e3904" width=200>

위와 같이 인식한 영수증 영역을 화면에 표시할 수 있다.

다음은, 인식한 결과를 통해 촬영한 사진을 편집해야한다.

## 촬영한 이미지 편집

인식한 결과를 통해 촬영한 사진에서 영수증 주변 영역을 제거해야한다.

먼저, 가장 최근 영수증 영역을 가져올 수 있도록 스캔 결과를 저장할 변수 `recentScanResult` 선언 후 `VNDetectRectanglesRequest` 콜백 클로저 내부에서 인식 성공 시 결과를 해당 변수에 저장한다.

```swift
actor DocumentScanner: Sendable {
  private var recentScanResult: VNRectangleObservation?
  
  func scanDocument(imageBuffer: CVImageBuffer, previewSize: CGRect) async throws -> CGRect? {
    return try await withCheckedThrowingContinuation { [weak self] continuation in
      guard let self else { continuation.resume(returning: nil); return }
      let request = VNDetectRectanglesRequest { (request: VNRequest, error: Error?) in
        guard let results = request.results as? [VNRectangleObservation],
              let rectangleObservation = results.first else {
          continuation.resume(returning: nil); return
        }
        
        Task {
          await self.updateRecentScanResult(rectangleObservation) // 인식한 결과 업데이트
          let rect = await self.transformBoundingBox(rectangleObservation, to: previewSize)
          continuation.resume(returning: rect)
        }
      }
      
      // ..중략
    }
  }
    
  private func updateRecentScanResult(_ rectangleObservation: VNRectangleObservation) {
    recentScanResult = rectangleObservation
  }
  // ..중략
}
```

> [!NOTE]
> **`DocumentScanner`를 [Actor](https://cultured-farmhouse-488.notion.site/Actor-Thread-Safe-6fce00f0c7474efe918e5cada4d0ff97?pvs=4)로 선언한 이유**
>
> `VNDetectRectanglesRequest`는 비동기로 인식 결과를 콜백 클로저를 통해 반환한다.
> 즉, `recentScanResult`에 값을 읽고, 쓰는 과정에서 **Data Race 발생** 가능성이 있다.
> 때문에 `DocumentScanner`의 타입을 Class -> **Actor**로 변경해 멀티 스레드 환경에서 **Thread Safe**하도록 하였다.

이후 촬영을 했을 때 촬영한 이미지를 편집하기 위해 `CIImage`를 사용해 인식한 영역만 가져와 새 이미지를 반환하도록 하였다.

### 코드

```swift
  func editImageWithScanResult(_ buffer: CVPixelBuffer) -> CIImage? {
    let ciImage = CIImage(cvImageBuffer: buffer)
    guard let recentScanResult else { return nil }
    
    let topLeft = recentScanResult.topLeft.scaled(to: ciImage.extent.size)
    let topRight = recentScanResult.topRight.scaled(to: ciImage.extent.size)
    let bottomLeft = recentScanResult.bottomLeft.scaled(to: ciImage.extent.size)
    let bottomRight = recentScanResult.bottomRight.scaled(to: ciImage.extent.size)

    return ciImage.applyingFilter("CIPerspectiveCorrection", parameters: [
      "inputTopLeft": CIVector(cgPoint: topLeft),
      "inputTopRight": CIVector(cgPoint: topRight),
      "inputBottomLeft": CIVector(cgPoint: bottomLeft),
      "inputBottomRight": CIVector(cgPoint: bottomRight),
    ])
  }
```

`applyingFilter()`는 `CIImage`에 필터를 적용하는 메서드이다. 파라미터로 적용할 필터와 `parameters`를 넘겨주면 그게 맞게 이미지를 편집해서 새 이미지를 만든다.

머니몽에선 원근 보정을 위해 `CIPerspectiveCorrection` 필터를 사용하였으며, Vector 값으로 `VNDetectRectanglesRequest` 통해 인식한 영수증의 좌표값을 이미지 사이즈에 맞게 스케일을 조정 후 넘겨주었다.

적용 가능한 필터 종류의 경우 [Core Image Filter Reference](https://developer.apple.com/library/archive/documentation/GraphicsImaging/Reference/CoreImageFilterReference/index.html#//apple_ref/doc/filter/ci/CIPerspectiveCorrection) 문서에서 확인할 수 있다.

### 결과

<img src="https://github.com/user-attachments/assets/a4c137f8-ff4e-4ed6-86a2-9ad9cc0d6a0c" width=200>

위와 같이 다양한 각도와 거리에서 촬영해도 비슷한 결과물을 얻을 수 있다.

# 마무리

영수증 스캔 기능을 직접 사용해보면서 OCR 모델이 영수증을 읽을 수 있도록 밀착해서 촬영해야하는 불편함을 느꼈다. 때문에 머니몽 사용자 또한 비슷한 불편함을 느꼈을 것이라 생각했다.

해결할 방법을 찾다 Vision 프레임워크를 통해 가능할 것 같다고 판단되서 테스트 후 머니몽 프로젝트에 적용시켰다.

배포 후 직접 사용해보면서 발견되는 문제들을 수정할 계획이다.