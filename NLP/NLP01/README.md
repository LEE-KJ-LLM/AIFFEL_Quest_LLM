# AIFFEL Campus Online Code Peer Review Templete
- 코더 : 이경준
- 리뷰어 : 장홍현


# PRT(Peer Review Template)
- [x]  **1. 주어진 문제를 해결하는 완성된 코드가 제출되었나요?**
    - 문제에서 요구하는 최종 결과물이 첨부되었는지 확인
        - 중요! 해당 조건을 만족하는 부분을 캡쳐해 근거로 첨부

    말뭉치 정제 → SentencePiece 학습 → `sp_tokenize()` 구현 → 감정 분류 → 토크나이저 비교까지 모두 실행되어 있고, 오류 없이 결과가 남아 있습니다. SentencePiece를 적용한 모델의 test accuracy가 84.87%로 기준인 80%를 넘었습니다.

    | 토크나이저 | Test Accuracy | Test Loss |
    |---|---:|---:|
    | SentencePiece Unigram | 84.87% | 0.3465 |
    | MeCab | **86.31%** | 0.3203 |
    | SentencePiece BPE | 84.81% | 0.3462 |

- [ ]  **2. 전체 코드에서 가장 핵심적이거나 가장 복잡하고 이해하기 어려운 부분에 작성된 
주석 또는 doc string을 보고 해당 코드가 잘 이해되었나요?**
    - 해당 코드 블럭을 왜 핵심적이라고 생각하는지 확인
    - 해당 코드 블럭에 doc string/annotation이 달려 있는지 확인
    - 해당 코드의 기능, 존재 이유, 작동 원리 등을 기술했는지 확인
    - 주석을 보고 코드 이해가 잘 되었는지 확인
        - 중요! 잘 작성되었다고 생각되는 부분을 캡쳐해 근거로 첨부

    핵심 코드는 문장을 숫자로 바꾸는 `sp_tokenize()`와, 모델을 학습하고 가장 좋은 가중치를 고르는 `fit_model()`이라고 생각했습니다. 아래처럼 이유를 적은 주석은 코드의 의도를 이해하는 데 도움이 되었습니다.

    ```python
    # 기존 실험과 같은 데이터 분할을 유지하기 위해 테스트와 중복된 리뷰를 제외한다.
    train_df = train_df[~train_df['document'].isin(test_df['document'])]
    ```

    다만 `SentimentClassifier`와 `fit_model()`에는 설명이 없어 주석만으로는 이해하기 어려웠습니다. `pack_padded_sequence`를 쓴 이유(padding을 빼고 실제 문장만 LSTM에 넣기)와 `best_state`를 저장하는 이유를 한 줄씩 적어 주시면 좋겠습니다.

- [x]  **3. 에러가 난 부분을 디버깅하여 문제를 해결한 기록을 남겼거나
새로운 시도 또는 추가 실험을 수행해봤나요?**
    - 문제 원인 및 해결 과정을 잘 기록하였는지 확인
    - 프로젝트 평가 기준에 더해 추가적으로 수행한 나만의 시도, 
    실험이 기록되어 있는지 확인
        - 중요! 잘 작성되었다고 생각되는 부분을 캡쳐해 근거로 첨부

    Unigram, BPE, MeCab을 같은 데이터, 같은 모델 구조, 같은 seed, 같은 사전 크기 설정(8,000)으로 비교해서, 토크나이저의 차이에 집중할 수 있었습니다. 리뷰용 사전에서는 `pad_id=0, unk_id=1`로 나누어 padding과 모르는 조각이 섞이지 않게 한 점도 좋았습니다.

    ```python
    model_type='bpe', character_coverage=0.9995,
    pad_id=0, unk_id=1, bos_id=-1, eos_id=-1
    ```

    문제를 해결한 과정의 기록은 찾지 못했습니다. 막혔던 부분이 있었다면 짧게라도 남겨 주시면 좋겠습니다. `vocab_size`를 바꾼 실험을 더하면 비교가 더 풍부해질 것 같습니다.

- [ ]  **4. 회고를 잘 작성했나요?**
    - 주어진 문제를 해결하는 완성된 코드 내지 프로젝트 결과물에 대해
    배운점과 아쉬운점, 느낀점 등이 기록되어 있는지 확인
    - 전체 코드 실행 플로우를 그래프로 그려서 이해를 돕고 있는지 확인
        - 중요! 잘 작성되었다고 생각되는 부분을 캡쳐해 근거로 첨부

    노트북에서 회고와 실행 흐름 그래프를 찾지 못했습니다. 결과표가 잘 정리되어 있으니, MeCab이 가장 높았던 결과를 어떻게 생각하는지와 배운 점, 아쉬운 점을 마지막에 적어 주시면 더 완성도 있는 프로젝트가 될 것 같습니다.

- [x]  **5. 코드가 간결하고 효율적인가요?**
    - 파이썬 스타일 가이드 (PEP8) 를 준수하였는지 확인
    - 코드 중복을 최소화하고 범용적으로 사용할 수 있도록 함수화/모듈화했는지 확인
        - 중요! 잘 작성되었다고 생각되는 부분을 캡쳐해 근거로 첨부

    학습과 평가를 `fit_model()`과 `evaluate()`로 묶어서, 세 토크나이저를 각각 한 줄로 실험한 점이 가장 인상적이었습니다.

    ```python
    sp_loss, sp_acc, sp_train_losses, sp_val_losses = fit_model(sp_train, sp_val, sp_test, sp.get_piece_size())
    mc_loss, mc_acc, _, _ = fit_model(mc_train, mc_val, mc_test, len(mecab_word_index))
    bpe_loss, bpe_acc, _, _ = fit_model(bpe_train, bpe_val, bpe_test, bpe.get_piece_size())
    ```

    작은 개선점으로는, 사용하지 않는 `Tokenizer` 클래스, `tokenize()`, `import os`를 정리하고 여러 셀에 나뉜 import를 맨 위로 모으면 더 깔끔할 것 같습니다.


# 회고(참고 링크 및 코드 개선)
```
# 리뷰어의 회고

같은 과제를 다른 방식으로 푼 코드를 비교해 볼 수 있어서 좋았습니다.
제 실험에서도 MeCab이 가장 높았고(86.49%), Unigram과 BPE는 거의 차이가 나지 않았습니다.
모델과 데이터 분할이 서로 다른데도 같은 경향이 나온 점이 흥미로웠습니다.

학습 결과를 보면 Validation Loss가 3 epoch(0.3447)에서 가장 낮고 이후 0.4189까지 올라갑니다.
과적합이 시작된 것으로 보이는데, 검증 정확도가 가장 좋았던 가중치로 되돌려 test를 평가한 점이 좋았습니다.

# 코드 개선 제안 (실행해 보지는 않았습니다)
# Unigram과 BPE에서 반복되는 학습, 변환 코드를 함수로 묶으면 vocab_size 실험도 쉽게 추가할 수 있습니다.

def run_spm(model_type, vocab_size=8000):
    prefix = f'nsmc_{model_type}_{vocab_size}'
    spm.SentencePieceTrainer.train(
        input='nsmc_train_corpus.txt', model_prefix=prefix,
        vocab_size=vocab_size, model_type=model_type,
        character_coverage=0.9995,
        pad_id=0, unk_id=1, bos_id=-1, eos_id=-1
    )
    processor = spm.SentencePieceProcessor(model_file=f'{prefix}.model')
    tensors = [
        sp_tokenize(processor, df['document'].tolist(), f'{prefix}.vocab')[0]
        for df in (train_df, val_df, test_df)
    ]
    return fit_model(*tensors, processor.get_piece_size())

# 참고 링크
# - SentencePiece: https://github.com/google/sentencepiece
# - 네이버 영화리뷰 데이터(NSMC): https://github.com/e9t/nsmc
```
