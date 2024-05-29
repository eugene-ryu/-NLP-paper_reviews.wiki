![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fbkf3jq%2FbtqDO1mPS42%2FejJJHbpKpnbNbchAGdnYTK%2Fimg.png)<br>
Paper: https://arxiv.org/pdf/1408.5882.pdf<br><br><br>

## Novelty
1) Very fast and strong with a single CNN layer (이전에도 CNN을 사용한 논문들은 존재했으나, 큰 효과가 없었음)<br>
2) Pre-trained word vector (Google negative300.bin) 사용<br><br><br>


## Abstract & Model Architecture
We report on a series of experiments with CNN trained on top of pre-trained word vectors for sentence-level classification tasks. We show that a simple CNN with little hyperparameter tuning and static vectors achieves excellent results on multiple benchmarks.

![](https://img1.daumcdn.net/thumb/R1280x0/?ascode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FQJsve%2FbtqDO2F3iyf%2FnY0JZGSJKzy202pYxOjJt0%2Fimg.png)<br><br>


## Matrix for Word vectors
x : input vector <br>
H : a filter size (h = [2,3,5])<br>
N : a number of vocabulary<br><br>


### 전처리 단계
**Step1.** concatenate a word vector to make a lookup table
x_(i) : word vector (one of the input)<br>

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FmMxbT%2FbtqDNmSM9JX%2Fnefwvk6MPwviiQq80v8RM0%2Fimg.png)<br>

⊕ : concatenation operator<br>
x_(i+j) : the concatenation of words x_(i), x_(i+1), ... , x_(i+j)<br><br><br>

**Step2.** Conduct a convolution operation with filter w to make a feature c_(i)<br>
w : a filter for convolution operation<br>
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fbs1RhX%2FbtqTfCyQtX3%2FkrhwwrqVQvTX9jONnFOB11%2Fimg.png)<br>
h : a window of h words (to produce a new feature)<br>
k : the dimension of a word vector (in this case, 300)<br>

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FKfb0p%2FbtqThZN25IL%2FKQTOLoQ03mEzn7XsV2sZrk%2Fimg.png)<br>

c_(i) : a feature (generated from a window of words x_(i:i+h-1) by the above equation)<br>
f : a non-linear function<br><br><br>

**Step3.** make a feature map with each feature c_(i)<br><br>
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fb7dydM%2FbtqTfBUeVae%2Fhi21FZKpBkMgFjltA9bok1%2Fimg.png)<br>
c is a subset of R^(n-h+1)<br><br><br>

**Step4.** apply a max-over-time pooling over the feature map c<br>
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FkH6S1%2FbtqS9ZH7dtQ%2F7HZZ4aHDRwtivpSOY2fJ10%2Fimg.png)<br>
maximum value c_hat as the feature corresponding to this particular filter.<br>
(The idea is to capture the most important feature - one with the highest value - for each feature map.)<br>

These features form the penultimate layer and are passed to a fully connected softmax layer whose output is the probability distribution over labels.<br>


위의 penultimate layer라는게 dropout을 말하는거 같다. dropout을 주면서, L2-norms을 weight vectors에 줬음. (여기서 weight vectors는 W를 말하는 듯. 이후 수식을 보면..)<br><br>
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FtOQJ5%2FbtqTfClxdSp%2FjROYJdM1Nx7hkXOCCXApO1%2Fimg.png)<br>
각 feature에서 max 값만을 취하기 때문에, filter의 개수인 m개 대로 penultimate layer z가 형성되는 듯<br><br><br>


## Used dataset & Experimental setup 
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2F9G61a%2FbtqTjDxs1eI%2FW6vIhszSrVxR7Ldof4p1ek%2Fimg.png)<br><br>
1) MR : 무비 리뷰 셋. positive/negative 분류 (binary)<br>
2) SST-1 : Stanford Sentiment Treebank -1, 위의 MR의 extension이지만 train/dev/test로 나눠져 있고, labels도 더 세부적이다. (very positive / positive / neutral / negative / very negative)<br>
3) SST-2 : Stanford SEntiment Treebank -2, SST-1과 같지만 neutral이 사라지고, positive/negative의 binary labels<br>
4) Subj : Subjectivity dataset으로 문장이 객관적인지 주관적인지를 classification <br>
5) TREC : TREC question dataset, 질문 문장을 5 종류의 질문 타입으로 나누는 것. (사람에 대한 질문인지, 장소에 대한 질문인지, 숫자 정보인지 등등)<br>
6) CR : 다양한 상품들에 대한 Customer Reviews를 모아놓은 것. positive/negative를 구분한다.<br>
7) MPQA : Opinion polarity detection <br><br><br>


## Hyperparameters and Training
mini-batch size = 50 (shuffled, and randomly select 10% of training data as the dev set)<br>
gradient check : SGD + Adadelta <br>
filter windows (h) = [3,4,5] with 100 features maps each<br>
activation function : ReLU<br>
dropout rate : 0.5<br>
L2 constraint (s) = 3 (코드에서는 squared값을 9로 해서 제약을 줌)<br><br>

pre-trained vectors는 구글의 negative-300.bin 사용<br>
때문에 vector dim은 300<br>
out-of-vocabulary 단어는 initialized randomly<br><br><br>


## Model variants
1) CNN-rand<br>
2) CNN-static<br>
3) CNN-non-static<br>
4) CNN-multi-channel<br><br>

cv-fold는 한 애들은 항상 10-fold<br>
unknown word vectors의 init은 uniform distribution으로 해줌<br><br><br>


## Multi-Channel vs. Single Channel Models
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbhlIU7%2FbtqTcPFx5I8%2FX4tDmmkp31FjpwLaEfIZHk%2Fimg.png)<br><br>
그럼에도 불구, 결과는 single (static or non-static) / multichannel 각각이 mixed 형태로 나타났다.<br><br>

그리고 이후에 fine-tuning process를 regularizing하기 위한 이후 작업이 필요하다.<br>
한 예시로, non-static portion을 위한 추가 channel을 사용하는 대신, <br>
single channel을 유지하고 training 과정 동안, extra dimensions 를 사용하게 했다.<br><br><br>

 

## Static vs. Non-static Representations
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fb5qZ2p%2FbtqS4NhqsED%2FkQK2AtqjSDal5YW4NWgY91%2Fimg.png)<br><br>