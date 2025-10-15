---
dataset_info:
  features:
  - name: case_id
    dtype: string
  - name: text
    dtype: string
  splits:
  - name: train
    num_bytes: 59 
    num_examples: 1
  download_size: 1415
  dataset_size: 59
configs:
- config_name: default
  data_files:
  - split: train
    path: data/train-*
---
