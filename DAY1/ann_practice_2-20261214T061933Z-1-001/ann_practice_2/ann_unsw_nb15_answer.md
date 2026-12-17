# ANN 실습 2 정답 코드 — ann_unsw_nb15

`ann_unsw_nb15.md` 의 단계별 **정답 코드**입니다. 코드는 `ann_unsw_nb15.ipynb` 와 똑같습니다.
먼저 안내서만 보고 직접 작성해 본 뒤, 막히거나 결과가 다를 때 이 문서와 비교하세요.

> 출력 결과는 실행 환경에 따라 소수점 아래 값이 조금 다를 수 있습니다.

---

## 1단계. 가져오기

```python
import os
# ann_hhs_breach 와 똑같이 CPU 로 훈련합니다. (torch 를 가져오기 전에 실행해야 합니다)
os.environ.setdefault('CUDA_VISIBLE_DEVICES', '-1')

import torch
import torch.nn as nn

import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
%matplotlib inline
```

---

## 2단계. 데이터 읽기

```python
df = pd.read_csv('data/UNSW_NB15_sample.csv')
print(len(df))
df.head()
```

```python
df = df.drop(columns=['id'])
df.columns
```

---

## 3단계. 데이터 정리 - 중복 행

```python
df.isna().sum().sum()
```

```python
print('중복 행:', df.duplicated().sum())

df = df.drop_duplicates().reset_index(drop=True)
print('남은 행:', len(df))
```

### ✏ 답: 중복을 지우지 않으면?

정확도는 **올라갑니다** (92.6% → 94.3%, 실험 과제 3). 하지만 믿으면 안 됩니다.
시험 데이터에 훈련 때 본 행과 똑같은 행이 섞여 있어서, 그만큼은 **외운 답**으로 맞힌 것입니다.
게다가 기준선도 58.2% → 67.1% 로 함께 바뀌어 **같은 시험이 아니게** 됩니다. 자세한 내용은 아래 실험 3 에 있습니다.

---

## 4단계. 정답 열 살펴보기 - 그리고 누수(leakage) 막기

```python
df['label'].value_counts()
```

```python
df['attack_cat'].value_counts()
```

---

## 5단계. 범주형과 연속형 나누기

```python
cat_cols = ['proto', 'service', 'state']
cont_cols = [col for col in df.columns if col not in cat_cols + ['attack_cat', 'label']]
y_col = 'label'

print(len(cat_cols), len(cont_cols))
```

---

## 6단계. 치우친 숫자에 log 씌우기

```python
df[['sbytes', 'dbytes', 'dur', 'rate']].describe()
```

```python
fig, axes = plt.subplots(1, 2, figsize=(10, 3))
axes[0].hist(df['sbytes'], bins=50)
axes[0].set_title('sbytes (raw)')   # 그래프 글꼴에 한글이 없어 제목은 영어로
axes[1].hist(np.log1p(df['sbytes']), bins=50)
axes[1].set_title('log1p(sbytes)');
```

```python
df[cont_cols] = np.log1p(df[cont_cols])
df[['sbytes', 'dbytes', 'dur', 'rate']].describe()
```

### ✏ 답: log1p 를 빼면 정확도가 크게 떨어질까?

**거의 떨어지지 않습니다** (92.6% → 92.3%, 실험 과제 2).
입력 바로 다음에 있는 `BatchNorm1d` 가 열마다 크기를 맞춰 주기 때문에, 이 데이터에서는 log1p 없이도 대부분 배울 수 있었습니다.
"이론상 좋은 전처리"가 실제로 얼마나 도움이 되는지는 **직접 재 봐야** 압니다.
(HHS 의 log 는 **정답**에 씌운 것이라 사정이 다릅니다 — 빼면 모델이 아무것도 배우지 못했습니다.)

---

## 7단계. Categorify

```python
for cat in cat_cols:
    df[cat] = df[cat].astype('category')

df['state'].cat.categories
```

```python
df['service'].cat.categories
```

---

## 8단계. 섞기 (shuffle)

```python
print(df['attack_cat'].head(5).tolist())
print(df['attack_cat'].tail(5).tolist())
```

```python
df = df.sample(frac=1, random_state=33).reset_index(drop=True)
df['attack_cat'].head(10).tolist()
```

---

## 9단계. 텐서로 바꾸기

```python
cats = np.stack([df[col].cat.codes.values for col in cat_cols], 1)
cats = torch.tensor(cats, dtype=torch.int64)

conts = np.stack([df[col].values for col in cont_cols], 1)
conts = torch.tensor(conts, dtype=torch.float)

y = torch.tensor(df[y_col].values, dtype=torch.int64)   # 회귀 때는 float, reshape(-1, 1)

cats.shape, conts.shape, y.shape
```

---

## 10단계. 임베딩 크기 정하기

```python
cat_szs = [len(df[col].cat.categories) for col in cat_cols]
emb_szs = [(size, min(50, (size + 1) // 2)) for size in cat_szs]
emb_szs
```

---

## 11단계. TabularModel 정의 - ann_hhs_breach 와 똑같은 모델

```python
class TabularModel(nn.Module):

    def __init__(self, emb_szs, n_cont, out_sz, layers, p=0.5):
        super().__init__()
        self.embeds = nn.ModuleList([nn.Embedding(ni, nf) for ni, nf in emb_szs])
        self.emb_drop = nn.Dropout(p)
        self.bn_cont = nn.BatchNorm1d(n_cont)

        layerlist = []
        n_emb = sum((nf for ni, nf in emb_szs))
        n_in = n_emb + n_cont

        for i in layers:
            layerlist.append(nn.Linear(n_in, i))
            layerlist.append(nn.ReLU(inplace=True))
            layerlist.append(nn.BatchNorm1d(i))
            layerlist.append(nn.Dropout(p))
            n_in = i
        layerlist.append(nn.Linear(layers[-1], out_sz))

        self.layers = nn.Sequential(*layerlist)

    def forward(self, x_cat, x_cont):
        embeddings = []
        for i, e in enumerate(self.embeds):
            embeddings.append(e(x_cat[:, i]))
        x = torch.cat(embeddings, 1)
        x = self.emb_drop(x)

        x_cont = self.bn_cont(x_cont)
        x = torch.cat([x, x_cont], 1)
        x = self.layers(x)
        return x
```

```python
torch.manual_seed(33)
model = TabularModel(emb_szs, conts.shape[1], 2, [100, 50], p=0.4)
model
```

---

## 12단계. 손실 함수와 옵티마이저

```python
criterion = nn.CrossEntropyLoss()
optimizer = torch.optim.Adam(model.parameters(), lr=0.01)
```

---

## 13단계. 훈련 / 시험 나누기 (80% / 20%)

```python
total = len(df)
test_size = int(total * .2)

cat_train = cats[:total-test_size]
cat_test = cats[total-test_size:]
con_train = conts[:total-test_size]
con_test = conts[total-test_size:]
y_train = y[:total-test_size]
y_test = y[total-test_size:]

len(cat_train), len(cat_test)
```

---

## 14단계. 훈련

```python
import time
start_time = time.time()

epochs = 300
losses = []

for i in range(epochs):
    i += 1
    y_pred = model(cat_train, con_train)
    loss = criterion(y_pred, y_train)
    losses.append(loss.item())

    if i % 25 == 1:
        print(f'epoch: {i:3}  loss: {loss.item():10.8f}')

    optimizer.zero_grad()
    loss.backward()
    optimizer.step()

print(f'epoch: {i:3}  loss: {loss.item():10.8f}')
print(f'\nDuration: {time.time() - start_time:.0f} seconds')
```

```python
plt.plot(range(epochs), losses)
plt.ylabel('Cross Entropy Loss')
plt.xlabel('epoch');
```

### ✏ 답: 첫 손실 0.82 는 몇 % 확률?

CrossEntropy 손실 = −ln(정답 클래스의 확률) 이므로, 정답 확률 ≈ e^(−0.82) ≈ **0.44 (44%)** 입니다.
훈련 전 모델은 두 클래스에 **대충 반반**을 주는 셈입니다 (완전히 반반이면 −ln(0.5) = 0.69).
마지막 손실 0.136 은 e^(−0.136) ≈ **0.87** — 정답 클래스에 평균 87% 정도의 확률을 준다는 뜻입니다.

---

## 15단계. 시험 데이터로 평가

```python
model.eval()
with torch.no_grad():
    y_val = model(cat_test, con_test)
    loss = criterion(y_val, y_test)
print(f'CE Loss: {loss:.8f}')
```

```python
print(y_val[:3])
pred = y_val.argmax(dim=1)   # 큰 점수의 위치 = 0(정상) 또는 1(공격)
print(pred[:3])
```

```python
correct = (pred == y_test).sum().item()
accuracy = correct / len(y_test)
print(f'{correct} out of {len(y_test)} = {accuracy:.1%} correct')
```

```python
majority = y_train.bincount().argmax()     # 훈련 데이터에서 가장 많은 클래스
baseline = (y_test == majority).float().mean().item()

print(f'가장 많은 클래스: {majority.item()} (1 = 공격)')
print(f'기준선 정확도 (항상 그 클래스를 답함): {baseline:.1%}')
print(f'모델 정확도                         : {accuracy:.1%}')
```

```python
pd.crosstab(pd.Series(y_test.numpy(), name='actual'),
            pd.Series(pred.numpy(), name='predicted'))
```

```python
tp = ((pred == 1) & (y_test == 1)).sum().item()   # 공격을 공격이라고 함
fp = ((pred == 1) & (y_test == 0)).sum().item()   # 정상을 공격이라고 함 (오탐)
fn = ((pred == 0) & (y_test == 1)).sum().item()   # 공격을 정상이라고 함 (미탐)

precision = tp / (tp + fp)
recall = tp / (tp + fn)
print(f'정밀도 (공격이라고 한 것 중 진짜 공격): {precision:.1%}')
print(f'재현율 (진짜 공격 중 잡아낸 것)      : {recall:.1%}')
```

```python
test_cats = df['attack_cat'][total-test_size:].values
result = pd.DataFrame({'attack_cat': test_cats, 'correct': (pred == y_test).numpy()})
result.groupby('attack_cat')['correct'].agg(['mean', 'count']).sort_values('mean')
```

```python
print(f'{"PREDICTED":>12} {"ACTUAL":>8}  ATTACK_CAT')
names = ['normal', 'attack']
for i in range(20):
    print(f'{i+1:2}. {names[pred[i]]:>8} {names[y_test[i]]:>8}  {test_cats[i]}')
```

---

## 16단계. 어떤 정보가 도움이 되나 - 그리고 너무 쉬운 신호 의심하기

```python
df.groupby('state', observed=True)['label'].agg(['mean', 'count']).sort_values('count', ascending=False)
```

```python
sttl_raw = np.expm1(df['sttl']).round().astype(int)   # log1p 를 되돌림
df.groupby(sttl_raw)['label'].agg(['mean', 'count']).sort_values('count', ascending=False).head(6)
```

---

## 17단계. 모델 저장하고 다시 불러오기

```python
if len(losses) == epochs:
    torch.save(model.state_dict(), 'UNSWClassModel.pt')
else:
    print('Model has not been trained. Consider loading a trained model instead.')
```

```python
model2 = TabularModel(emb_szs, conts.shape[1], 2, [100, 50], p=0.4)
model2.load_state_dict(torch.load('UNSWClassModel.pt'))
model2.eval()  # 꼭 실행하세요!
```

---

## 18단계. 새로운 흐름 판정하기

```python
def predict_flow(mdl, flow):
    # 범주 이름 -> 훈련 때 정해진 번호
    codes = []
    for col in cat_cols:
        categories = list(df[col].cat.categories)
        codes.append(categories.index(flow[col]))
    xcats = torch.tensor([codes], dtype=torch.int64)

    # 6단계와 똑같이 log1p
    xconts = torch.tensor([[np.log1p(flow[col]) for col in cont_cols]], dtype=torch.float)

    with torch.no_grad():
        probs = torch.softmax(mdl(xcats, xconts), dim=1)[0]
    attack = probs[1].item()
    print(f'공격일 확률: {attack:.1%}  ->  {"공격" if attack > 0.5 else "정상"}')
    return attack
```

```python
raw = pd.read_csv('data/UNSW_NB15_sample.csv')
show = ['proto', 'service', 'state', 'spkts', 'sbytes', 'dbytes', 'sttl', 'attack_cat']

web = raw[(raw['attack_cat'] == 'Normal') & (raw['service'] == 'http')].iloc[0]
print(web[show].to_dict())
p = predict_flow(model2, web)
```

```python
exploit = raw[(raw['attack_cat'] == 'Exploits') & (raw['service'] == 'http')].iloc[0]
print(exploit[show].to_dict())
p = predict_flow(model2, exploit)
```

### ✏ 답: `web['dbytes'] = 26136` 으로 바꾸면?

```python
web = raw[(raw['attack_cat'] == 'Normal') & (raw['service'] == 'http')].iloc[0].copy()
web['dbytes'] = 26136
p = predict_flow(model2, web)
```

실행 결과:

```
공격일 확률: 85.4%  ->  공격
```

41.5% (정상) 가 85.4% (공격) 로 **판정이 바뀝니다.** 받은 바이트 하나만 Exploits 흐름과 같게 바꿨을 뿐입니다.
이 실험망에서는 HTTP 로 큰 응답을 받는 흐름이 공격 쪽에 많았다는 뜻입니다.
`.copy()` 를 붙이지 않으면 `raw` 원본이 바뀌므로 붙여 두었습니다.

---

## 실험 과제 정답

각 실험은 **기본 코드에서 한 곳만 바꾼 뒤, 바꾼 단계부터 끝까지 다시 실행**한 결과입니다.

### 결과 요약

| 실험 | 바꾼 내용 | 행 수 | 기준선 | 정확도 | 정밀도 | 재현율 |
|---|---|---|---|---|---|---|
| 기본 | — | 22,903 | 58.2% | 92.6% | 91.7% | 96.0% |
| 1 | TTL 열 3개 빼기 | 22,903 | 58.2% | 92.2% | 90.9% | 96.1% |
| 2 | log1p 빼기 | 22,903 | 58.2% | 92.3% | 90.9% | 96.4% |
| 3 | 중복 지우지 않기 | 30,000 | **67.1%** | **94.3%** | 93.5% | 98.4% |
| 4 | 공격 종류 10가지 | 22,903 | 41.8% | 77.1% | — | — |
| 5 | 훈련에서 Reconnaissance 빼기 | 22,903 | 58.2% | 92.6% | 92.8% | 94.6% |

---

### 실험 1. TTL 열 빼기

**5단계**에 한 줄을 더합니다.

```python
cat_cols = ['proto', 'service', 'state']
cont_cols = [col for col in df.columns if col not in cat_cols + ['attack_cat', 'label']]
cont_cols = [col for col in cont_cols if col not in ['sttl', 'dttl', 'ct_state_ttl']]   # 추가
y_col = 'label'
```

> 17단계에서 모델을 다시 만들 때도 `conts.shape[1]` 을 쓰므로 따로 고칠 곳은 없습니다.

**결과:** 정확도 92.6% → **92.2%**. 거의 그대로입니다.

**해석 — 여기서 결론을 잘못 내리기 쉽습니다.**

- "TTL 을 빼도 성능이 그대로니 모델은 TTL 에 기대지 않았다" — **아닙니다.**
  TTL 을 빼자 모델은 **같은 정보를 담은 다른 열**로 옮겨 갔을 가능성이 큽니다.
  공격 장비에서 나온 패킷은 TTL 뿐 아니라 창 크기(`swin`, `dwin`), 연결 상태(`state`), 패킷 간격 같은 값에도 **그 장비의 습관**이 남습니다.
- 그래서 **열 하나를 빼는 것만으로는 "실험망의 흔적"을 지울 수 없습니다.**
- 이 모델이 실험망 밖에서도 통하는지 확인하는 유일한 방법은 **다른 네트워크에서 모은 데이터로 시험**하는 것입니다.
  연구에서도 UNSW-NB15 로 훈련한 모델이 다른 데이터셋에서는 성능이 크게 떨어진다는 보고가 많습니다.

> 입력을 하나씩 빼며 기여도를 보는 방법(*ablation*)은 유용하지만, **정보가 여러 열에 겹쳐 있으면** 하나를 빼도 티가 나지 않습니다.

---

### 실험 2. log1p 빼기

**6단계**의 이 줄을 실행하지 않습니다.

```python
# df[cont_cols] = np.log1p(df[cont_cols])
```

**18단계**의 `predict_flow` 안에서도 `np.log1p(...)` 를 빼야 훈련과 전처리가 같아집니다.

```python
xconts = torch.tensor([[flow[col] for col in cont_cols]], dtype=torch.float)
```

**결과:** 정확도 92.6% → **92.3%**, 마지막 훈련 손실 0.136 → 0.138. 차이가 거의 없습니다.

**해석:**

- 입력 바로 뒤의 `BatchNorm1d` 가 열마다 평균 0, 표준편차 1 로 맞춰 주므로, 이 데이터에서는 치우침이 큰 문제가 되지 않았습니다.
- HHS 실험 4 (정답에서 log 빼기) 에서는 모델이 **아무것도 배우지 못했습니다.** 차이는 log 를 **어디에** 씌웠느냐입니다.

| | log 를 뺀 곳 | 결과 | 이유 |
|---|---|---|---|
| HHS | **정답** (유출 인원) | 기준선보다 못함 | 손실(MSE)이 초대형 사고 몇 건에 끌려감. 정답 쪽에는 BatchNorm 이 없음 |
| UNSW | **입력** (바이트·패킷) | 거의 그대로 | 입력은 BatchNorm 이 크기를 맞춰 줌 |

> 그래도 log1p 를 쓰는 편이 안전합니다. 데이터가 바뀌어 더 극단적인 값이 들어오면 BatchNorm 만으로는 부족할 수 있습니다.

---

### 실험 3. 중복 지우지 않기

**3단계**의 중복 제거 줄을 실행하지 않습니다.

```python
print('중복 행:', df.duplicated().sum())

# df = df.drop_duplicates().reset_index(drop=True)
print('남은 행:', len(df))
```

> ⚠ 이미 3단계를 실행했다면 **커널을 재시작**하고 처음부터 다시 실행해야 합니다.

**결과:** 정확도 **94.3%**, 정밀도 93.5%, 재현율 98.4%. 모든 숫자가 올라갔습니다.

**해석 — 좋아진 게 아닙니다.**

- 행이 30,000 개로 늘었고, 늘어난 7,097 행은 **이미 있는 행의 복사본**입니다.
  섞은 뒤 나누면 복사본 상당수가 훈련과 시험 양쪽에 들어가, 시험 데이터 일부는 **훈련 때 본 행 그대로**입니다.
- 기준선도 58.2% → **67.1%** 로 바뀌었습니다. 중복은 대부분 공격 행(같은 도구의 반복)이라 공격 비율이 올라간 것입니다.
  **시험 문제가 달라졌으니 정확도를 직접 비교하면 안 됩니다.** (HHS 실험 3 에서 섞지 않았을 때와 같은 상황입니다)
- 실무에서 이런 실수를 하면 "94% 모델"을 보고했다가, 실제 운영에서 처음 보는 트래픽을 만나 성능이 떨어지게 됩니다.

> **시험용을 떼기 전에 중복을 지웁니다.** 시험 데이터가 정말 "처음 보는 데이터"인지 항상 확인하세요.

---

### 실험 4. 공격 종류 10가지

네 곳을 바꿉니다.

```python
# 5단계
y_col = 'attack_cat'

# 9단계 — 글자인 attack_cat 을 번호로 바꿔 정답으로 씀
df['attack_cat'] = df['attack_cat'].astype('category')
cats = np.stack([df[col].cat.codes.values for col in cat_cols], 1)
...
y = torch.tensor(df[y_col].cat.codes.values, dtype=torch.int64)

# 11단계 (17단계의 model2 도 똑같이)
model = TabularModel(emb_szs, conts.shape[1], 10, [100, 50], p=0.4)

# 15단계 "처음 20개" 셀
names = list(df['attack_cat'].cat.categories)
```

> 15단계의 정밀도·재현율 셀은 "1 = 공격" 을 전제로 하므로 이 실험에서는 의미가 없습니다. 건너뛰세요.
> 공격 종류별 정답률 셀은 그대로 쓸 수 있습니다.

**결과:** 정확도 **77.1%** (기준선 41.8%, 항상 `Normal` 이라고 답함).

| attack_cat | 정답률 | 시험 건수 |
|---|---|---|
| Worms | 0% | 2 |
| Backdoor | 1.8% | 55 |
| DoS | 2.0% | 249 |
| Analysis | 5.2% | 77 |
| Shellcode | 42.1% | 38 |
| Reconnaissance | 63.9% | 299 |
| Fuzzers | 72.4% | 566 |
| Normal | 85.6% | 1,914 |
| Exploits | 90.9% | 893 |
| Generic | 93.4% | 487 |

무엇으로 착각했는지 표로 세어 보면 (행 = 실제, 열 = 예측, 일부):

| 실제 \ 예측 | Exploits | 정답 칸 |
|---|---|---|
| DoS (249) | **234** | 5 |
| Backdoor (55) | **52** | 1 |
| Analysis (77) | **61** | 4 |
| Reconnaissance (299) | 94 | 191 |

```python
pd.crosstab(pd.Series([names[k] for k in y_test.numpy()], name='actual'),
            pd.Series([names[k] for k in pred.numpy()], name='predicted'))
```

**해석:**

- 정상/공격 구분(92.6%)은 잘하지만, **어떤 공격인지**는 훨씬 어렵습니다.
- DoS·Backdoor·Analysis 는 거의 전부 **Exploits** 로 답합니다. 두 가지 이유가 겹칩니다.
  1. **흐름 하나만 보면 비슷하다** — 모두 TCP 로 서버에 뭔가를 보내는 흐름입니다. 흐름 하나의 숫자로는 "무엇을 하려는지"까지 드러나지 않습니다.
  2. **건수 차이** — Exploits 는 4,441건, Backdoor 는 277건입니다. 헷갈릴 때 많은 쪽을 답하면 손실이 덜 나오므로 모델은 큰 클래스로 쏠립니다.
- Worms 는 시험 데이터에 **2건**뿐이라 정답률 0% 도 의미 있는 숫자가 아닙니다.

> **정확도 77% 라는 한 숫자에는 "DoS 를 하나도 못 잡는다"는 사실이 숨어 있습니다.** 클래스별로 꼭 나눠 보세요.

---

### 실험 5. 처음 보는 공격 — 훈련에서 Reconnaissance 빼기

**13단계** 셀 끝에 세 줄을 더합니다. 시험 데이터는 그대로 두고, **훈련 데이터에서만** 정찰 공격을 뺍니다.

```python
total = len(df)
test_size = int(total * .2)

cat_train = cats[:total-test_size]
cat_test = cats[total-test_size:]
con_train = conts[:total-test_size]
con_test = conts[total-test_size:]
y_train = y[:total-test_size]
y_test = y[total-test_size:]

# 추가: 훈련 데이터에서 정찰(Reconnaissance) 흐름을 뺀다
keep = (df['attack_cat'][:total-test_size] != 'Reconnaissance').values
cat_train, con_train, y_train = cat_train[keep], con_train[keep], y_train[keep]

len(cat_train), len(cat_test)
```

**결과:** 훈련 행 18,323 → 17,152. 시험 데이터의 Reconnaissance 정답률 99.0% → **97.3%**.

**해석:**

- 한 번도 보지 못한 정찰 공격을 **97% 나 "공격"으로 잡았습니다.** 모델이 정찰 공격의 이름은 몰라도, **다른 공격과 닮은 점**(실험 4 의 표에서 정찰을 Exploits 로 착각한 것처럼)으로 공격이라고 판단한 것입니다.
- 하지만 이걸 "처음 보는 공격도 잡는다"로 일반화하면 안 됩니다.
  정찰 공격도 **같은 실험망의 같은 공격 장비**에서 나왔습니다. 실험 1 에서 본 "장비의 흔적"을 공유하고 있을 가능성이 큽니다.
- 같은 실험을 다른 데이터셋(예: NSL-KDD)에서 해 보면 사정이 다릅니다. NSL-KDD 는 시험 파일에 훈련 파일에 없는 공격이 17종류 들어 있는데,
  같은 모델로 무작위로 뗀 시험에서는 99.8% 이던 정확도가 그 시험 파일에서는 **약 77%** 로 떨어집니다. (공격 재현율은 약 65%)

> 처음 보는 공격을 잡는지는 **어떻게 처음인지**에 달려 있습니다. 같은 실험망의 다른 공격과, 다른 곳에서 온 새로운 공격은 전혀 다른 문제입니다.

---

## 한 장 정리 — 전체 코드 흐름

```
1  import                              → torch, pandas
2  read_csv + drop id                  → df (30,000행)
3  drop_duplicates                     → df (22,903행), 중복 7,097행 제거
4  value_counts                        → label (공격 13,504 / 정상 9,399), attack_cat 은 채점용으로만
5  cat_cols / cont_cols / y_col        → 3개 / 39개 / 'label'
6  np.log1p                            → 치우친 입력 펴기
7  astype('category')                  → 번호 붙이기
8  sample(frac=1)                      → 섞기 (파일은 공격 종류순)
9  torch.tensor                        → cats (22903×3), conts (22903×39), y (22903, int64)
10 emb_szs                             → [(132,50), (13,7), (6,3)]
11 TabularModel                        → 99 → 100 → 50 → 2
12 CrossEntropyLoss + Adam             → lr=0.01
13 split                               → 18,323 / 4,580
14 300 epochs                          → 훈련 손실 0.136, 약 40초
15 argmax + baseline + crosstab        → 정확도 92.6% vs 기준선 58.2%, 정밀도 91.7%, 재현율 96.0%
16 groupby                             → INT 90% 공격, sttl 31 은 전부 정상 (실험망의 흔적)
17 save / load                         → UNSWClassModel.pt
18 predict_flow + softmax              → 정상 41.5%, Exploits 100.0%
```
