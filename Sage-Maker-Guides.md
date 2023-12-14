# Transforming model into .tar.gz file

Go to the path of your models files and type the following command:

```
tar -czvf roberta_model.tar.gz config.json pytorch_model.bin vocab.json merges.txt tokenizer.json special_tokens_map.json tokenizer_config.json training_args.bin label_encoder.pkl
```