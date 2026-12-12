# Free 330 GB RAM in Your Browser

A simple guide to using Kaggle Notebooks as free cloud compute for data science and AI work.

Found via Code With Nishant on Facebook: https://www.facebook.com/reel/1619679892808914/

## What Kaggle gives you

- CPU session: 4 cores, 30 GB RAM, up to 12 hours.
- GPU T4 x2 session: 2 NVIDIA Tesla T4 GPUs, 4 cores, 29 GB RAM, up to 12 hours.
- TPU session: 96 CPU cores, 330 GB RAM, up to 9 hours.
- GPU quota: about 30 hours per week, sometimes higher.
- Saved output space: 20 GB in `/kaggle/working`.

Availability can change. Kaggle may queue free GPU or TPU sessions at busy times.

## Start in 2 minutes

1. Open https://www.kaggle.com/code
2. Sign in with Google.
3. Click **New Notebook**.
4. Open **Settings**.
5. Choose **Accelerator**.
6. Pick **TPU** for the 330 GB RAM machine, or **GPU T4 x2** for GPU training.
7. Run the starter notebook in this repo to check your machine.
8. Save a version before the session ends so output files stay saved.

## Which one should you pick?

Pick **TPU** when your laptop crashes on big data, large arrays, or heavy CPU work.

Pick **GPU T4 x2** when you train PyTorch, TensorFlow, or other GPU models.

Pick **CPU** for normal notebooks, cleaning data, charts, and small models. Save GPU and TPU quota for heavy work.

## Keep your work safe

- Save outputs to `/kaggle/working`.
- Click **Save Version** before you stop.
- Download important files after saving.
- Do not leave a session idle. Idle sessions still waste quota.
- Do not use Kaggle as a server, miner, or always-on host. It is for data science and ML work.

## Starter notebook

Open `starter-check.ipynb`, upload it to Kaggle, choose TPU or GPU, and run all cells. It prints CPU, RAM, disk, GPU, and TPU details it can detect.

## Credit

Guide shared by Code With Nishant. Kaggle is owned by Google. This repo is a community guide, not an official Kaggle project.
