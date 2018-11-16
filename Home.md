decode_length 관련
- 디코딩 되는 사이즈는 `<EOS>`가 나오는 순간까지로 설정하거나 강제로 길이를 제한할 수 있다.
- 기본 디코딩 사이즈는 `인코딩 사이즈 + 50`
- `<EOS>`가 나오는 순간까지만 디코딩을 하려면 problem.py (problem을 정의한 파일)에서 다음과 같이 정의해야 한다.
```python
def hparams(self, defaults, unused_model_hparams):
 p.stop_at_eos = int(True) # False일 경우 EOS에서 멈추지 않는다.
```
- 디코딩 사이즈를 강제로 제한할 경우 다음과 같이 problem.py에 정의해야 한다.
```python
def generate_samples(self, data_dir, tmp_dir, dataset_split):
  return text2text_txt_tab_iterator(data_path)
```
`text2text_txt_tab_iterator` -> text_problem.py에서 복사하여 재정의하여 사용
```python
def text2text_txt_tab_iterator(txt_path):
  """Yield dicts for Text2TextProblem.generate_samples from lines of txt_path.

  Args:
    txt_path: path to txt file with a record per line, source and target
      are tab-separated.

  Yields:
    {"inputs": inputs, "targets": targets}
  """
  for line in txt_line_iterator(txt_path):
    if line and "\t" in line:
      parts = line.split("\t", 1)
      inputs, targets = parts[:2]
      yield {"inputs": inputs.strip(), "targets": targets.strip(), "decode_length": 0} # No additional decoding (input_length == output_length)
```

EOS 토큰을 강제로 append하고 싶지 않을 경우
text2text_generate_encoded in text_problem.py
```python
def text2text_generate_encoded(sample_generator,
                               vocab,
                               targets_vocab=None,
                               has_inputs=True):
  """Encode Text2Text samples from the generator with the vocab."""
  targets_vocab = targets_vocab or vocab
  for sample in sample_generator:
    if has_inputs:
      sample["inputs"] = vocab.encode(sample["inputs"])
      sample["inputs"].append(text_encoder.EOS_ID) # EOS 추가 부분
    sample["targets"] = targets_vocab.encode(sample["targets"])
    sample["targets"].append(text_encoder.EOS_ID) # EOS 추가 부분
    yield sample
```