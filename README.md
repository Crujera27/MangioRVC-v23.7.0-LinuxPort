This is kind of a workaround to make [Mangio RVC](https://github.com/Mangio621/Mangio-RVC-Fork) work on Linux too.

### 1. Download the origianl project

With training (requires an Nvidia GPU with CUDA Support)

```bash
wget -O Mangio-RVC-v23.7.0_INFER_TRAIN.7z \
"https://huggingface.co/MangioRVC/Mangio-RVC-Huggingface/resolve/main/Mangio-RVC-v23.7.0_INFER_TRAIN.7z"
```

For non-Nvidia GPUs (not tested but should be the same except for the file download)

```bash
wget -O Mangio-RVC-v23.7.0_INFER.7z "https://huggingface.co/MangioRVC/Mangio-RVC-Huggingface/resolve/main/Mangio-RVC-v23.7.0_INFER.7z"
```


### 2. Install Python 3.10.14

⚠️ This is the latest version I was able to run with the v23.7.0

```bash
pyenv install 3.10.14
pyenv local 3.10.14
```

### 3. Create and activate a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate
```

### 4. Install dependencies

Make sure pip is **23.0.1**.

```bash
pip install --upgrade pip==23.0.1
pip install -r requirements.txt
```

### 5. Run the web interface

Create a script `goweb.sh`:

```bash
#!/bin/bash
.venv/bin/python infer-web.py --pycmd python3 --port 7897
```

Then run it:

```bash
chmod +x goweb.sh
./goweb.sh
```

I know this isn’t the cleanest Linux setup, but it work. And if it works, I’m not changing it.
