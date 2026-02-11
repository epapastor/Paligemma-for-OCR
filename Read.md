Proyecto: 

Proyecto de Reconocimiento Óptico de Caracteres (OCR) usando el modelo PaliGemma 2 (3B) con fine-tuning eficiente mediante LoRA, aplicado al dataset CORD v2 (recibos comerciales).

Tecnologias:

- Modelo: google/paligemma2-3b-mix-448 de Google
- Plataforma: Hugging Face
- PyTorch
- Transformers
- PEFT (LoRA)
- JiWER (CER / WER)

dataset

-naver-clova-ix/cord-v2
-Imágenes de recibos + texto anotado
-Se usa valid_line como ground truth


Pipeline: 

Conversión del JSON a texto plano (formato OCR).
Formato compatible con PaliGemma (<image> ocr\n).
Inferencia con modelo base (8-bit quantization).

Evaluación con:
- CER (Character Error Rate)
- WER (Word Error Rate)
Fine-tuning eficiente usando LoRA