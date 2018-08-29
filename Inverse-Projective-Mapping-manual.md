Inverse projective mapping (IPM) 알고리즘은 카메라로 촬영한 영상에서 3차원 공간의 임의의 한 평면으로 역투영 (inverse projection) 하는 것을 말한다. 이 알고리즘은 카메라와 영상 속의 물체 사이의 거리 정보를 알아내기 위해 많이 사용하며, 자동차의 around-view 시스템에서는 여러대의 카메라에서 추출한 IPM 이미지를 정합하여 자동차 위에서 내려다 보고 있는 듯한 영상을 만들어준다. 본 글에서는 1개의 카메라에 대해 IPM 이미지를 얻는 방법에 대해 기록한다.

## 1. Projective Mapping

역투영 방법을 알기 위해, 3차원 공간상의 피사체에서 반사된 빛이 이미지 평면에 투영되는 모델을 이해해야 한다.

+ Camera model
    + 핀홀카메라모델(pinhole camera model)

    핀홀카메라모델은 피사체에서 반사된 빛이 작은 구멍(pinhole)을 통해서 이미지 평면에 역상으로 투영되는 모델을 말한다.

    + 투영(projection)

    + 호모그래피(homography)

    Projective mapping은 한 평면(3차원 공간상의 평면)을 다른 평면(이미지 평면)으로 대응시키는 것을 말하며, 이때 두 평면의 대응관계를 호모그래피(homography)라고 한다.

## 2. Camera parameters

+ Intrinsic parameter
    + 심도(focal length)
    + 소실점(principle point)
    + 픽셀(pixel)
    + 화각(FoV, field of view)
    + 종횡비(aspect ratio)
    + 왜곡(distortion)

+ Extrinsic parameter
    + 좌표계(coordinate system)
    + 위치 및 자세(position, pose)
    + 상대거리(displacement)
    + 오일러각(Euler angle?)

+ Calibration
    + Zhang's method
    + 최적화기법(optimization method)

## 3. Inverse Projective Mapping

+ A. Implementation

+ B. Examples
