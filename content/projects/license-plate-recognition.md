---
title: "License Plate Recognition with Low-Light Enhancement"
date: 2022-04-14
weight: 5
kicker: "Computer Vision"
description: "Detecting vehicle license plates and reading them with deep learning, including photos taken in low light."
tech: ["Python", "PyTorch", "YOLOv5", "TrOCR", "Zero-DCE", "OpenCV", "Hugging Face Transformers", "Gradio"]
repo: "https://github.com/nkshash/licence-plate-detect/"
---

## Overview

An end-to-end pipeline that finds license plates in an image and reads the text on them. It also includes an optional step for dark, low-light photos, where plates are hardest to read.

## How it works

1. **Enhance (optional):** a Zero-DCE network brightens low-light images.
2. **Detect:** a custom-trained YOLOv5 model locates plates, keeping detections with confidence above 0.5.
3. **Crop:** each detected plate is cut out of the image.
4. **Read:** a TrOCR transformer model reads the characters on each cropped plate.
5. **Output:** the annotated image, the cropped plates, and the recognised text.

## Features

- Command-line script for processing a single image, with options to save or display the results and to turn on low-light enhancement
- A local Gradio web demo where you upload an image and see the detected plates and recognised text
- A choice of TrOCR models for the reading step

## What I learned

- Combining separately trained models (detection, enhancement and text recognition) into one pipeline, where errors in an early step carry through to later ones
- Running deep learning models efficiently on GPU or CPU
- Packaging a model as a simple web demo
