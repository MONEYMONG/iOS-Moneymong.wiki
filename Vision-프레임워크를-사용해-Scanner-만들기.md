<img src="https://github.com/user-attachments/assets/ad322f6c-4cfd-433a-b379-a5e18783ffc1" width=100%>

## 목차
- [들어가며](#들어가며)
  - [문제 및 목표](#문제-및-목표)
- [Vision 프레임워크를 사용해 Scanner 구현](#Vision-프레임워크를-사용해-Scanner-구현)

# 들어가며

머니몽은 아이폰 카메라로 촬영한 영수증 사진을 네이버 클라우드의 OCR 모델과 연동해 손쉽게 장부를 작성할 수 있는 서비스를 제공한다.

네이버 클라우드의 OCR 모델은 높은 정확도를 자랑하지만, 정확도를 최대로 활용하려면 사용자는 영수증의 모든 정보가 명확히 보이도록 촬영해야 한다.

<img src="https://github.com/user-attachments/assets/1c3b2d13-f86a-4bbe-bea8-c308b0c2d2fe" width=200>

위 사진과 같이, 사용자가 영수증의 정보를 명확히 인식시키기 위해 카메라에 밀착하여 촬영해야 하는 불편함이 있다. 이러한 문제는 곧 서비스 이용에 불편함을 초래할 가능성이 높다고 판단되었다. 실제로 머니몽의 사용자는 영수증 촬영을 통해 장부를 작성하는 비율 보다 직접 영수증의 정보를 입력해 장부를 작성하는 비율이 높았다.

이 문제를 해결하기 위해 Scanner를 구현하여 촬영 각도와 거리가 달라지더라도 일관된 결과물을 얻을 수 있도록 개선하는 것이 목표이다.

## 문제 및 목표

### 문제

- 촬영 결과물에 따라 인식 결과가 달라지는 문제

### 목표

- Scanner를 통해 촬영 각도, 거리가 달라지더라도 일관된 결과물을 얻을 수 있도록하는 것


# Vision 프레임워크를 사용해 Scanner 구현

Scanner를 구현하기 위해선 Vision 프레임워크를 사용해야한다. 

Vision 프레임워크에서는 `VNDocumentCameraViewController`라는 문서 스캔을 위한 인터페이스를 제공한다. 해당 인터페이스를 사용하면 추가적인 구현 없이 손쉽게 Scanner를 구현할 수 있지만, UI를 커스텀할 수 없다는 문제가 있다.

기존 UI를 유지하면서 스캔 기능을 추가하기 위해선 `VNDetectRectanglesRequest`를 사용해 사각형의 영역을 추출 후 추출한 사각형 영역을 통해 촬영한 이미지를 편집하는 방법으로 Custom Scanner를 구현해야 한다.

## VNDetectRectanglesRequest


















