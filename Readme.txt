This project is a NLP-powered phishing email classifier tested with different ML implementations. It evaluates performance across approaches, include TF-IDF and the DistillBert transformer.

The dataset can be accessed at: https://huggingface.co/datasets/puyang2025/seven-phishing-email-datasets

Loading the dataset and additional setup steps are outlined with inline code comments:
#STEP 1: Load the dataset
#Data uses binary labels: 0 = safe, 1 = phishing
splits = {'train': 'train.parquet', 'test': 'test.parquet'}
df = pd.read_parquet("hf://datasets/puyang2025/seven-phishing-email-datasets/" + splits["train"])