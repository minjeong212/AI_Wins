# ANN 실습 정답 코드 — ann_hhs_breach

`ann_hhs_breach.md` 의 단계별 **정답 코드**입니다. 코드는 `ann_hhs_breach.ipynb` 와 똑같습니다.
먼저 안내서만 보고 직접 작성해 본 뒤, 막히거나 결과가 다를 때 이 문서와 비교하세요.

> 출력 결과는 실행 환경에 따라 소수점 아래 값이 조금 다를 수 있습니다.

---

## 1단계. 가져오기

```python
import os
# ann_security 와 똑같이 CPU 로 훈련합니다. (torch 를 가져오기 전에 실행해야 합니다)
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
df = pd.read_csv('data/HHSBreaches.csv')
print(len(df))
df.head()
```

```python
df = df.rename(columns={
    'Name of Covered Entity': 'name',
    'State': 'state',
    'Covered Entity Type': 'entity_type',
    'Individuals Affected': 'individuals',
    'Breach Submission Date': 'date',
    'Type of Breach': 'breach_type',
    'Location of Breached Information': 'location',
    'Business Associate Present': 'ba_present',
})
df = df.drop(columns=['Web Description'])
df.head()
```

---

## 3단계. 데이터 정리 — 실제 데이터에서만 필요한 단계

```python
# 빈칸이 있는 열 확인
df.isna().sum()
```

```python
# 빈칸이 있는 행과 중복 신고를 버립니다.
df = df.dropna()
df = df.drop_duplicates(subset=['name', 'date', 'individuals'])
print(len(df))
```

```python
df['location'].value_counts().head(10)
```

```python
df['breach_main'] = df['breach_type'].str.split(',').str[0].str.strip()
df['location_main'] = df['location'].str.split(',').str[0].str.strip()
df['n_locations'] = df['location'].str.count(',') + 1

df[['location', 'location_main', 'n_locations']].head()
```

### ✏ 답: 가짜 데이터에는 왜 이 단계가 없었나?

가짜 데이터는 **코드로 생성**했기 때문입니다. 만들 때부터 모든 칸을 채웠고, 같은 사고를 두 번 만들지 않았고,
한 칸에 값 하나만 넣었습니다. 실제 데이터는 사람이 신고서를 작성하므로 빈칸·중복 신고·여러 값 묶음이 생깁니다.
실무에서는 이런 **정리 작업이 전체 작업 시간의 대부분**을 차지하는 경우가 많습니다.

---

## 4단계. 예측할 값에 log 씌우기

```python
df['individuals'].describe()
```

```python
df['log_individuals'] = np.log10(df['individuals'])

fig, axes = plt.subplots(1, 2, figsize=(10, 3))
axes[0].hist(df['individuals'], bins=50)
axes[0].set_title('individuals (raw)')   # 그래프 글꼴에 한글이 없어 제목은 영어로
axes[1].hist(df['log_individuals'], bins=50)
axes[1].set_title('log10(individuals)');
```

---

## 5단계. 날짜에서 특성 뽑기

```python
date = pd.to_datetime(df['date'], format='%m/%d/%Y')
df['Year'] = date.dt.year
df['Month'] = date.dt.month
df['Weekday'] = date.dt.strftime('%a')
df[['date', 'Year', 'Month', 'Weekday']].head()
```

---

## 6단계. 범주형과 연속형 나누기

```python
cat_cols = ['state', 'entity_type', 'breach_main', 'location_main', 'ba_present', 'Month', 'Weekday']
cont_cols = ['Year', 'n_locations']
y_col = ['log_individuals']
```

### ✏ 답: `Month` 는 숫자인데 왜 범주형인가?

1. **순환한다:** 12월과 1월은 붙어 있지만 숫자로는 11 차이입니다. 연속형으로 넣으면 모델이 둘을 가장 먼 값으로 봅니다.
2. **크기에 의미가 없다:** 6월이 3월의 "두 배"인 것은 아닙니다.
3. **월마다 다른 패턴**이 있을 수 있습니다 (예: 연말 감사 시즌에 신고가 몰림). 임베딩은 월마다 따로 벡터를 배우므로 이런 패턴을 잡을 수 있습니다.

같은 이유로 ann_security 에서도 `Hour` 를 범주형으로 썼습니다.

---

## 7단계. Categorify — 글자를 번호로

```python
for cat in cat_cols:
    df[cat] = df[cat].astype('category')

df['breach_main'].cat.categories
```

```python
df['location_main'].cat.categories
```

---

## 8단계. 섞기 (shuffle)

```python
df = df.sample(frac=1, random_state=33).reset_index(drop=True)
```

---

## 9단계. 텐서로 바꾸기

```python
cats = np.stack([df[col].cat.codes.values for col in cat_cols], 1)
cats = torch.tensor(cats, dtype=torch.int64)

conts = np.stack([df[col].values for col in cont_cols], 1)
conts = torch.tensor(conts, dtype=torch.float)

y = torch.tensor(df[y_col].values, dtype=torch.float).reshape(-1, 1)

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

## 11단계. 모델 정의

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
model = TabularModel(emb_szs, conts.shape[1], 1, [100, 50], p=0.4)
model
```

---

## 12단계. 손실 함수와 옵티마이저

```python
criterion = nn.MSELoss()  # 훈련 중에 제곱근을 씌워 RMSE 로 봅니다
optimizer = torch.optim.Adam(model.parameters(), lr=0.01)
```

---

## 13단계. 훈련 / 시험 나누기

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
    loss = torch.sqrt(criterion(y_pred, y_train))  # RMSE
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
plt.ylabel('RMSE Loss')
plt.xlabel('epoch');
```

### ✏ 답: 손실 그래프가 평평해진다는 것은?

모델이 **훈련 데이터에서 배울 수 있는 것을 거의 다 배웠다**(수렴했다)는 뜻입니다.
epoch 를 더 늘려도 손실은 조금밖에 줄지 않습니다. 성능을 더 올리려면 반복 횟수가 아니라
**모델 구조나 입력 정보**를 바꿔야 합니다. (실험 과제 2 에서 확인)

---

## 15단계. 평가 — 그리고 기준선과 비교하기

```python
model.eval()
with torch.no_grad():
    y_val = model(cat_test, con_test)
    rmse = torch.sqrt(criterion(y_val, y_test)).item()
print(f'모델 RMSE: {rmse:.4f}')
```

```python
baseline = y_train.mean()
baseline_rmse = torch.sqrt(criterion(baseline.expand_as(y_test), y_test)).item()

print(f'기준선 RMSE (항상 평균을 답함): {baseline_rmse:.4f}')
print(f'모델 RMSE                    : {rmse:.4f}')
print(f'개선 비율                     : {(1 - rmse / baseline_rmse) * 100:.1f}%')
```

```python
print(f'모델의 예측은 보통 약 {10 ** rmse:.1f}배 정도 빗나갑니다.')
```

```python
print(f'{"PREDICTED":>12} {"ACTUAL":>12}')
for i in range(20):
    pred = 10 ** y_val[i].item()
    actual = 10 ** y_test[i].item()
    print(f'{i+1:2}. {pred:10,.0f} {actual:12,.0f}')
```

---

## 16단계. 어떤 정보가 도움이 되나

```python
df.groupby('breach_main', observed=True)['log_individuals'].agg(['mean', 'count']).sort_values('mean')
```

```python
df.groupby('entity_type', observed=True)['log_individuals'].agg(['mean', 'count']).sort_values('mean')
```

---

## 17단계. 모델 저장하고 불러오기

```python
if len(losses) == epochs:
    torch.save(model.state_dict(), 'HHSBreachRegrModel.pt')
else:
    print('Model has not been trained. Consider loading a trained model instead.')
```

```python
model2 = TabularModel(emb_szs, conts.shape[1], 1, [100, 50], p=0.4)
model2.load_state_dict(torch.load('HHSBreachRegrModel.pt'))
model2.eval()  # 꼭 실행하세요!
```

---

## 18단계. 새로운 사고 예측하기

```python
def predict_breach(mdl, breach):
    # 범주 이름 -> 훈련 때 정해진 번호
    codes = []
    for col in cat_cols:
        categories = list(df[col].cat.categories)
        codes.append(categories.index(breach[col]))
    xcats = torch.tensor([codes], dtype=torch.int64)

    xconts = torch.tensor([[breach[col] for col in cont_cols]], dtype=torch.float)

    with torch.no_grad():
        z = mdl(xcats, xconts).item()
    print(f'예측: 약 {10 ** z:,.0f}명 유출 (log10 = {z:.2f})')
    return z
```

```python
# 병원 네트워크 서버 해킹, 협력업체(Business Associate) 관련
hacking = {'state': 'CA', 'entity_type': 'Healthcare Provider', 'breach_main': 'Hacking/IT Incident',
           'location_main': 'Network Server', 'ba_present': 'Yes',
           'Month': 3, 'Weekday': 'Mon', 'Year': 2026, 'n_locations': 2}

z = predict_breach(model2, hacking)
```

```python
# 같은 병원에서 종이 서류를 잘못 버린 경우
paper = dict(hacking, breach_main='Improper Disposal', location_main='Paper/Films',
             ba_present='No', n_locations=1)

z = predict_breach(model2, paper)
```

### ✏ 답: `entity_type` 을 `'Business Associate'` 로 바꾸면?

```python
ba = dict(hacking, entity_type='Business Associate')
z = predict_breach(model2, ba)
```

실행 결과:

```
예측: 약 5,316명 유출 (log10 = 3.73)
```

병원(`Healthcare Provider`, 3,573명)보다 **더 크게** 예측합니다. 16단계 표에서도 협력업체의 평균(4.01)이
병원(3.76)보다 높았으므로 그럴듯합니다. 협력업체(청구 대행, IT 업체 등)는 **여러 병원의 데이터를 한꺼번에** 다루기 때문에
한 번 사고가 나면 피해가 커지는 경향이 있습니다.

---

## 실험 과제 정답

각 실험은 **기본 코드에서 한 곳만 바꾼 뒤, 바꾼 단계부터 끝까지 다시 실행**한 결과입니다.

### 결과 요약

| 실험 | 바꾼 내용 | 훈련 손실 (마지막) | 모델 RMSE | 기준선 RMSE | 개선 비율 |
|---|---|---|---|---|---|
| 기본 | — | 0.851 | 0.8026 | 0.8760 | 8.4% |
| 1 | `Year` 빼기 | 0.862 | 0.8012 | 0.8760 | 8.5% |
| 2-a | 층 `[200, 100]`, `p=0.2` (더 크게, 규제 약하게) | **0.666** | 0.8436 | 0.8760 | **3.7%** |
| 2-b | 층 `[50]` (더 작게) | 0.860 | 0.8002 | 0.8760 | 8.7% |
| 2-c | `lr=0.001`, `epochs=500` | 1.001 | 0.8187 | 0.8760 | 6.5% |
| 3 | 섞지 않기 | 0.883 | 0.7251 | 0.7862 | 7.8% |
| 4 | log 빼기 | 1,384,000 | 4,833,199 | 4,829,259 | **−0.1%** |

---

### 실험 1. `Year` 빼기

**6단계**를 이렇게 바꿉니다.

```python
cat_cols = ['state', 'entity_type', 'breach_main', 'location_main', 'ba_present', 'Month', 'Weekday']
cont_cols = ['n_locations']          # 'Year' 를 뺐습니다
y_col = ['log_individuals']
```

> 17단계에서 모델을 다시 만들 때도 `conts.shape[1]` 을 쓰므로 따로 고칠 곳은 없습니다.
> 18단계의 예시 딕셔너리에 `'Year'` 가 남아 있어도 `cont_cols` 에 없으면 쓰이지 않습니다.

**결과:** 개선 비율 8.4% → 8.5%. **거의 변화 없음.**

**해석:** 연도는 이 예측에 거의 도움이 되지 않습니다. 쓸모없는 입력을 빼도 성능이 떨어지지 않는다면
**더 단순한 모델이 낫습니다.** 입력을 하나씩 빼 보며 기여도를 확인하는 방법을 *ablation* 이라고 합니다.

---

### 실험 2. 모델 크기 · 규제 · 학습률 바꾸기

**11단계**의 모델 생성 줄 (17단계의 `model2` 줄도 똑같이 바꿔야 저장한 모델을 불러올 수 있습니다):

```python
# 2-a: 더 크게, 드롭아웃 약하게
model = TabularModel(emb_szs, conts.shape[1], 1, [200, 100], p=0.2)

# 2-b: 더 작게
model = TabularModel(emb_szs, conts.shape[1], 1, [50], p=0.4)
```

**12단계 · 14단계** (2-c):

```python
optimizer = torch.optim.Adam(model.parameters(), lr=0.001)   # 12단계
epochs = 500                                                 # 14단계
```

**결과와 해석:**

- **2-a 과적합(overfitting):** 훈련 손실은 0.666 으로 **가장 낮은데** 시험 RMSE 는 0.8436 으로 **가장 나쁩니다.**
  모델이 커지고 드롭아웃이 약해지자 훈련 데이터를 **외워 버린** 것입니다. 훈련 손실만 보면 안 되는 이유입니다.
- **2-b:** 층을 줄여도 성능이 오히려 조금 좋아졌습니다 (8.7%). 정보가 적은 데이터에는 **작은 모델로 충분**합니다.
- **2-c:** 학습률을 10분의 1로 줄이자 500번을 돌려도 훈련 손실이 1.0 에 머뭅니다. **아직 덜 배운 상태(underfitting)** 입니다.
  학습률이 작으면 더 많은 epoch 가 필요합니다.

> 결론: 어떤 설정도 개선 비율을 10% 넘게 올리지 못했습니다. 15단계의 교훈 그대로
> **성능의 상한선은 모델이 아니라 데이터가 정합니다.**

---

### 실험 3. 섞지 않기

**8단계** 셀을 실행하지 않습니다. (또는 주석 처리)

```python
# df = df.sample(frac=1, random_state=33).reset_index(drop=True)
```

> ⚠ 이미 8단계를 실행했다면 **커널을 재시작**하고 처음부터 8단계만 빼고 실행해야 합니다.

**결과:** 모델 RMSE 0.7251, 기준선 0.7862, 개선 비율 7.8%.

**해석:**

- 파일이 날짜순(최근 → 과거)이므로, 섞지 않으면 **뒤 20% 인 오래된 사고(2009년 ~ 2016년 초)** 가 시험 데이터가 됩니다.
- RMSE 숫자 자체는 낮아졌지만 **시험 데이터가 바뀌었으므로 기본 실험과 RMSE 를 직접 비교하면 안 됩니다.**
  기준선 RMSE 도 함께 바뀐 것(0.8760 → 0.7862)이 그 증거입니다. 그래서 **개선 비율**로 비교합니다.
- 개선 비율은 8.4% → 7.8% 로 조금 낮아졌습니다. 다른 시기의 데이터로 배운 규칙은 그대로 통하지 않는 경우가 있습니다.
- 실제 서비스에서는 늘 "과거로 배워 미래를 예측"해야 합니다. 그래서 시계열 성격이 있는 데이터는 **일부러 날짜로 나눠** 평가하기도 합니다.

---

### 실험 4. log 빼기

**4단계**의 `log_individuals` 를 만드는 줄을 바꿉니다.

```python
df['log_individuals'] = df['individuals']   # log10 을 씌우지 않음 (이름은 그대로 둠)
```

> 15단계의 "몇 배 빗나가나" 셀과 예측 비교 셀은 `10 ** ...` 로 되돌리므로 이 실험에서는 의미가 없습니다. 건너뛰세요.

**결과:**

```
epoch:   1  loss: 1385000 정도
epoch: 300  loss: 1384000 정도      ← 300번 동안 거의 줄지 않음
모델 RMSE: 4,833,199   기준선 RMSE: 4,829,259   개선 비율: -0.1%
```

**해석:**

- 손실 그래프가 **거의 수평선**입니다. 모델이 아무것도 배우지 못했습니다.
- 정답 값이 수백 ~ 1억 9천만으로 너무 크고 치우쳐 있어서, 오차 대부분이 **극소수의 초대형 사고**에서 나옵니다.
  모델의 출력은 0 근처에서 시작하고 `lr=0.01` 로는 수백만 단위까지 거의 움직이지 못합니다.
- 결국 **항상 평균을 답하는 기준선보다도 못한** 모델이 됩니다 (개선 비율이 음수).
- 4단계의 log 변환 한 줄이 이 모델을 "쓸모없는 모델"에서 "기준선보다 나은 모델"로 바꾼 것입니다.
  **정답 값의 분포를 먼저 확인하는 습관**이 중요합니다.

---

## 한 장 정리 — 전체 코드 흐름

```
1  import                              → torch, pandas
2  read_csv + rename + drop            → df (8,116행)
3  dropna + drop_duplicates + split    → df (8,080행), breach_main, location_main, n_locations
4  np.log10                            → log_individuals
5  to_datetime                         → Year, Month, Weekday
6  cat_cols / cont_cols / y_col        → 7개 / 2개 / 1개
7  astype('category')                  → 번호 붙이기
8  sample(frac=1)                      → 섞기
9  torch.tensor                        → cats (8080×7), conts (8080×2), y (8080×1)
10 emb_szs                             → [(52,26), (4,2), (7,4), (8,4), (2,1), (12,6), (7,4)]
11 TabularModel                        → 49 → 100 → 50 → 1
12 MSELoss + Adam                      → lr=0.01
13 split                               → 6,464 / 1,616
14 300 epochs                          → 훈련 손실 0.85
15 eval + baseline                     → RMSE 0.80 vs 0.88 (8.4% 개선)
16 groupby                             → 해킹이 평균 4배 큼
17 save / load                         → HHSBreachRegrModel.pt
18 predict_breach                      → 새 사고 예측
```
