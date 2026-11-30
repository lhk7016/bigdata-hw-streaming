# Streaming Algorithms - Bloom Filter & Count-Min Sketch

UCI Online Retail 구매 이벤트 데이터(541,909건)를 한 줄씩 읽는 스트림으로 처리하면서 Bloom Filter와 Count-Min Sketch를 직접 구현하고, 정확한 결과(set, dict)와 정확도·메모리·처리 시간을 비교한 실험.

- Bloom Filter: (고객, 상품) 쌍의 구매 이력 존재 여부 판정
- Count-Min Sketch: 상품(StockCode)별 구매 횟수 추정

## 구성

- `streaming_algorithms.ipynb` : 전체 코드 (데이터 준비 → 알고리즘 구현 → Ground Truth → 실험 → 파라미터 비교)
- `figures/` : 노트북에서 저장한 그림
- `results/` : 실험 결과 CSV
- `report/report.pdf` : 보고서

데이터는 노트북 실행 시 https://archive.ics.uci.edu/dataset/352/online+retail 에서 자동으로 내려받는다.

## 실행

```
pip install -r requirements.txt
jupyter notebook streaming_algorithms.ipynb
```
