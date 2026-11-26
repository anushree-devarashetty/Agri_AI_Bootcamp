# Agri-AI Bootcamp — 20 Colab notebooks

`day1.ipynb` … `day20.ipynb`, one per day of the course, in the same five phases:

| Phase | Days | Topic |
|---|---|---|
| 1 | 1–4 | ML Fundamentals |
| 2 | 5–8 | Deep Learning & PyTorch |
| 3 | 9–12 | CNNs & Crop Disease |
| 4 | 13–16 | Object Detection & Yield |
| 5 | 17–20 | Transformers & Ag-Agents |

## Structure of every notebook

1. **Explained** — the concept in plain language, the agriculture example, the pitfall
2. **Setup** — installs and device check
3. **Data** — loads or simulates the day's dataset
4. **Starter code from the course** — reference snippet (markdown, not meant to run)
5. **Worked solution** — complete, runnable, with printed diagnostics and plots
6. **Your turn** — 3 exercises, scaffolded
7. **Dataset and references**

## Running them

Upload to Colab (`File → Upload notebook`) and run top to bottom.
Days 5–20 are marked GPU: set `Runtime → Change runtime type → T4 GPU`.
Days 1–4 run fine on CPU.

### Datasets

Kaggle and Roboflow need an API token, so each notebook **simulates** its dataset
with the same columns/shapes and shows the real download command in a comment.
Swap it in when you have `kaggle.json` or a Roboflow key — nothing else in the
notebook has to change except the class count.

For the image days this means a small synthetic leaf set (green patches =
healthy, green with brown lesions = diseased). Day 16 synthesises a YOLO-format
pepper-counting dataset, labels included, so the training loop is real even
before you download anything.

## Verification

Days 1–17 were executed end to end on CPU in a clean environment and pass with no
errors (day 16 includes a real 20-epoch YOLOv8n fine-tune). Days 18–20 download
CLIP/BLIP weights from Hugging Face, which was blocked in the test sandbox — their
API calls were checked against `transformers` 5.x and the Day 20 Gradio UI was
built with stubbed models. Run those three on Colab, where the downloads work.

Numbers printed in the notebooks are illustrative — they come from simulated data.
