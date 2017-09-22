
# CNN (Convolutional Neural Network)

패딩

왜 (제로)패딩을 사용할까? 앞에서 본 것과 같이 CONV 레이어를 통과하면서 spatial 크기를 그대로 유지하게 해준다는 점 외에도, 패딩을 쓰면 성능도 향상된다. 만약 제로 패딩을 하지 않고 valid convolution (패딩을 하지 않은 convolution)을 한다면 볼륨의 크기는 CONV 레이어를 거칠 때마다 줄어들게 되고, 가장자리의 정보들이 빠르게 사라진다.



***


# R-CNN (Region CNN)

간단히 말하자면, R-CNN은 Input image에서 수많은 Object 후보들을 찾아내고(Selective Search) 이들을 모두 CNN에 넣어서 Feature를 뽑아낸다. 그리고 뽑아낸 Feature들을 SVM등의 Classifier에 넣어서 분류작업을 수행하고 NMS와 같은 기법으로 Bounding Box를 이미지 위에 그려내는 방법이다. 다음 그림은 전체적인 과정에 대한 이해를 도와준다.

R-CNN의 Training을 느리게 만드는 가장 주된 이유는 3단계 파이프라인의 사용에 있다.
* 사용할 CNN을 Train해야한다. 이때는 주로 이미 알려진 Network 중 성능이 좋은 모델의 가중치를 가져와 fine-tuning한다.
* fine-tune된 CNN에 맞게 SVM을 fitting 해야한다.
* Bounding Box Regression를 학습시켜야한다.

이 3개의 단계가 순차적으로 일어나기 때문에 학습시간이 비교적 오래걸릴 수 밖에 없다. 또한 힘들게 train시킨 R-CNN을 사용하여 Object Detection을 할 때에도 느린것은 마찬가지다. Input image에서 수많은 Object 후보들을 뽑아내고 이들을 연산량이 많은 CNN에 모두 집어 넣기 때문이다. 게다가, 이미지에서 추출한 Object 후보가 직사각형인 경우, CNN이 요구하는 input size로(일반적으로 정사각형) 이미지를 warp해야 하기 때문에 이 과정에서 이미지의 왜곡이 일어나 학습결과에 부정적인 영향을 끼칠 수 있다는 것도 R-CNN의 단점이다. 이 단점들은 나쁘지 않은 성능을 발휘하는 R-CNN임임에도 실제로 잘 사용되지 못하게 만들었고, 사용자로 하여금 다른 방법론을 강구하도록 만들었다. 



Q : 왜 SVM을 썻는가?
A : 성능이 더 좋았기 때문에


***


# SPP-Net (Spatial Pyramid Pooling)


나는 Multiple-Object Detection을 하려고 한다. R-CNN을 쓰려고 보니, Input image에서 Object 후보들을 찾는 것 까지는 좋은데, 이들을 Conv layer의 Input size로 Warp할때 정보왜곡현상이 생긴다는 점이 마음에 들지 않았다. 그런데 잘 생각해보니 Input image를 굳이 먼저 자르지 않더라도 Conv layer에서 이미지를 여러개의 filter로 잘라서 Feature Extracting을 수행한다. 즉, Conv layer에서 Cropping과 Warping의 기능을 할 수 있을 것 같다. 그래서 다음과 같이 순서를 바꿔보았다.


전체 Input image를 Conv layer에 넣고 Feature를 추출한 후, 검출된 Feature들을 SPP-layer에 입력한다. 그리고 그 결과를 Fully-Connected layer의 입력으로 사용한다.

SPP-Net에서는 이러한 구조적 순서 변화를 통해 인위적인 image crop이나 warp을 통한 정보손실을 막을 수 있었고, R-CNN과 달리 CNN 연산이 한번만 요구되므로 속도도 훨씬 빨라질 수 있었다.


***


# Fast R-CNN

  Fast R-CNN에서는 SPP-Net을 사용하다가 'bin의 갯수와 Model의 성능이 크게 상관없다'라는 경험적 데이터에 근거하여 하나의 bin만을 사용한 것이다. 이 방법으로 SPP-Net의 3단계 파이프라인에서 오는 학습단계의 성능(시간)문제를 해결할 수 있었으며, SPP-Net에서 Conv Net을 학습시키지 못했던 문제또한 개선하였다.(SVM->Softmax) 이 작다면 작을 수 있는 변화가 모델의 큰 변화를 주도한 셈이다. (SPP-Net에서 사용한 SPP를 single-level로 사용)

"ROI Pooling" Layer
  Conv. Layer을 통해서 나오 Feature Map에서 ROI 영역을 Pooling 하여 (X,X)로 만든다.
  ex) 21x14 -> 3x2 max pooling with stride (3,2) -> Output 7x7
  ex) 35x42 -> 5x6 max pooling with stride (5,6) -> Output 7x7

1. Takes an input and a set of bounding boxes. ex) 1000, 2000 개
2. Generate convolutional feature maps.
3. For each bbox, get a fixed-length feature verctor form ROI pooling layer
4. Outputs have two information
  K+1 class labels
  Bounding box locations

문제점 : Test-time 중 Selective Search 시간이 오래 걸린다. 2초. 기존 R-CNN에서는 큰 비중이 아니었지만, 속도가 빨라진 현재 Fast R-CNN에서는 큰 비중을 차지한다. Selective Search 는 GPU가 아닌 CPU에서 돈다.


***

# Faster R-CNN
(RPN(Region Proposal Network) + Fast R-CNN)