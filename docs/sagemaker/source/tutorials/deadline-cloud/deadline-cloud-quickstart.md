# Fine-tune FLUX.2 Klein with LoRA on AWS Deadline Cloud

This tutorial shows you how to fine-tune [FLUX.2 Klein](https://huggingface.co/black-forest-labs/FLUX.2-klein-base-4B) with LoRA using 🤗 [diffusers](https://github.com/huggingface/diffusers) and [peft](https://github.com/huggingface/peft), then generate images at scale — all orchestrated as jobs on [AWS Deadline Cloud](https://aws.amazon.com/deadline-cloud/).

AWS Deadline Cloud is a fully managed service for running compute-intensive workloads. You define jobs using [Open Job Description](https://github.com/OpenJobDescription/openjd-specifications) templates, submit them to a queue, and Deadline Cloud handles scheduling work across a fleet of GPU instances. When generating multiple images, work is automatically parallelized across available workers.

📓 The full source code is available in the [deadline-cloud-samples](https://github.com/aws-deadline/deadline-cloud-samples/tree/mainline/job_bundles/flux2_klein_lora) repository.

## Prerequisites

- An AWS account with a [Deadline Cloud farm](https://docs.aws.amazon.com/deadline-cloud/latest/userguide/getting-started.html) and GPU fleet (NVIDIA A10G recommended)
- A queue associated with the GPU fleet
- The [Deadline Cloud CLI](https://github.com/aws-deadline/deadline-cloud) installed on your workstation
- 20–50 training images of your subject (`.jpg`, `.png`, `.jpeg`, or `.webp`)

## How it works

The sample provides two job bundles:

1. **lora_training** — Fine-tunes FLUX.2 Klein on your image dataset using LoRA, producing a `.safetensors` adapter file. Training takes 15–45 minutes on a single GPU.
2. **image_generation** — Loads the base model with your trained adapter and generates images from text prompts. Multiple images are parallelized across workers.

Both jobs use `diffusers` and `peft` under the hood — the same libraries you'd use locally, but running on managed GPU infrastructure.

## Submit the training job

Clone the samples repository and submit the training job:

```bash
git clone https://github.com/aws-deadline/deadline-cloud-samples.git
cd deadline-cloud-samples/job_bundles/flux2_klein_lora
```

Submit with the GUI:

```bash
deadline bundle gui-submit ./lora_training
```

Or directly via CLI:

```bash
deadline bundle submit ./lora_training \
  --queue-id <gpu-queue-id> \
  --parameter DatasetPath=~/training_images \
  --parameter InstancePrompt="a photo of ohwx dog" \
  --parameter OutputDir=/tmp/lora_output \
  --parameter MaxTrainSteps=1500 \
  --parameter Resolution=512
```

Use a unique trigger word (like `ohwx`) so the learned concept doesn't conflict with existing model knowledge.

### Training parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| Model Version | `flux.2-klein-base-4b` or `flux.2-klein-4b` | `flux.2-klein-base-4b` |
| Dataset Path | Directory containing training images | — |
| Instance Prompt | Text describing your subject (include trigger word) | — |
| Resolution | Training image resolution in pixels | 512 |
| Network Dim | LoRA rank (higher = more capacity) | 16 |
| Max Training Steps | Number of training iterations | 1500 |
| Output Directory | Where to save trained weights | — |

### Download the trained adapter

```bash
deadline job download-output \
  --job-id <training-job-id> \
  --queue-id <gpu-queue-id>
```

This gives you a `flux2_klein_lora.safetensors` file — a portable LoRA adapter you can use with any diffusers pipeline.

## Submit the image generation job

```bash
deadline bundle submit ./image_generation \
  --queue-id <gpu-queue-id> \
  --parameter LoRAPath=/tmp/lora_output/flux2_klein_lora.safetensors \
  --parameter Prompt="a photo of ohwx dog wearing a tuxedo" \
  --parameter OutputDir=/tmp/generated_images \
  --parameter NumImages=4
```

When `NumImages` is greater than 1, Deadline Cloud distributes the work across multiple workers for faster generation.

### Generation parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| LoRA Path | Path to trained `.safetensors` file | — |
| Prompt | Text description (include your trigger word) | — |
| Number of Images | Total images to generate | 1 |
| Width | Output width in pixels | 1024 |
| Height | Output height in pixels | 1024 |
| Inference Steps | Number of denoising steps | 50 |
| Guidance Scale | Classifier-free guidance scale | 4.0 |

### Download generated images

```bash
deadline job download-output \
  --job-id <generation-job-id> \
  --queue-id <gpu-queue-id>
```

## Tips

- **Dataset size** — 20–50 high-quality images work well for most subjects.
- **Training steps** — Start with 1500. Increase if outputs don't resemble your subject.
- **Network dim** — 16 is a good default. Use 32 for complex or abstract concepts.
- **Captions** — Optionally add `.txt` caption files alongside each image for higher-quality results.

## What's next?

- Browse more [sample job bundles](https://github.com/aws-deadline/deadline-cloud-samples) for Deadline Cloud
- Learn about [Open Job Description](https://github.com/OpenJobDescription/openjd-specifications) templates
- Read the [AWS Deadline Cloud Developer Guide](https://docs.aws.amazon.com/deadline-cloud/latest/developerguide/) for fleet setup and configuration
- Explore [FLUX.2 Klein](https://huggingface.co/black-forest-labs/FLUX.2-klein-base-4B) on the Hugging Face Hub