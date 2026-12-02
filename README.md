# Colab Uncensored / Abliterated LLM Launcher (Ollama + Hugging Face)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kacalayar/colabe/blob/main/colab_ollama_uncensored.ipynb)

Notebook ini mempermudah Anda menjalankan berbagai model **Qwen** dan **DeepSeek-R1-Distill** versi *abliterated / uncensored* dari Hugging Face di **Google Colab Free (T4 16GB VRAM)** menggunakan **Ollama**, lengkap dengan **Gradio Chat UI** dan **OpenAI-Compatible API** via **Cloudflare Tunnel**.

## Cara Menggunakan

1. Klik tombol **Open In Colab** di atas (pastikan repo sudah di-push ke GitHub), atau buka [Google Colab](https://colab.research.google.com/) dan upload [`colab_ollama_uncensored.ipynb`](./colab_ollama_uncensored.ipynb).
2. Pastikan runtime menggunakan GPU: **Runtime → Change runtime type → T4 GPU**.
3. Jalankan cell 1 sampai 6 secara berurutan.

## Format Model Hugging Face (`hf.co/...`)

Di **Cell 4**, Anda bisa memilih preset yang sudah disediakan atau mengisi kolom `CUSTOM_MODEL` dengan repo **GGUF** apa pun dari Hugging Face menggunakan format:

```text
hf.co/<username>/<nama-repo-gguf>:<kuantisasi>
```

Contoh:
- `hf.co/mradermacher/DeepSeek-R1-Distill-Qwen-7B-abliterated-GGUF:Q4_K_M`
- `hf.co/bartowski/DeepSeek-R1-Distill-Qwen-14B-abliterated-GGUF:Q4_K_M`

## Rekomendasi Kuantisasi untuk Colab Free (T4 16GB VRAM)

| Ukuran Model | Kuantisasi Disarankan | Estimasi VRAM (4K Context) | Status di T4 16GB |
| :--- | :--- | :--- | :--- |
| **1.5B – 3B** | `Q6_K` / `Q8_0` | ~2–4 GB | Sangat cepat & lega |
| **7B – 8B** | `Q4_K_M` / `Q5_K_M` | ~5.5–7 GB | Paling ideal & cepat |
| **14B** | `Q4_K_M` | ~10–11.5 GB | Bisa jalan (jaga `num_ctx` di `4096`) |
| **32B+** | `Q4_K_M` | ~20+ GB | Tidak muat penuh di VRAM T4 (butuh L4/A100) |

## Menghubungkan ke Aplikasi Eksternal (Cell 5)

Cell 5 akan menghasilkan URL publik `https://xxxx.trycloudflare.com`. Gunakan konfigurasi berikut di **Open WebUI**, **SillyTavern**, atau script Python:

- **Base URL:** `https://xxxx.trycloudflare.com/v1`
- **API Key:** `ollama`
- **Model:** Nama model yang Anda pull di Cell 4

## Tips Agar Hemat Waktu
- Aktifkan `USE_GDRIVE_CACHE = True` di **Cell 2** jika ingin menyimpan file model di Google Drive agar tidak perlu mengunduh ulang saat sesi Colab terputus.
