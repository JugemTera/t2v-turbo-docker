# T2V-Turbo Docker Image
FROM nvidia/cuda:11.8.0-cudnn8-devel-ubuntu22.04

# Set environment variables
ENV DEBIAN_FRONTEND=noninteractive
ENV PYTHONUNBUFFERED=1
ENV CUDA_HOME=/usr/local/cuda
ENV PATH=${CUDA_HOME}/bin:${PATH}
ENV LD_LIBRARY_PATH=${CUDA_HOME}/lib64:${LD_LIBRARY_PATH}

# Install system dependencies
RUN apt-get update && apt-get install -y \
    python3.10 \
    python3.10-dev \
    python3-pip \
    git \
    wget \
    curl \
    vim \
    build-essential \
    libgl1-mesa-glx \
    libglib2.0-0 \
    libsm6 \
    libxext6 \
    libxrender-dev \
    libgomp1 \
    ffmpeg \
    libavcodec-dev \
    libavformat-dev \
    libavutil-dev \
    libswscale-dev \
    && rm -rf /var/lib/apt/lists/*

# Set python3.10 as default python
RUN update-alternatives --install /usr/bin/python python /usr/bin/python3.10 1 && \
    update-alternatives --install /usr/bin/pip pip /usr/bin/pip3 1

# Upgrade pip
RUN pip install --no-cache-dir --upgrade pip setuptools wheel

# Set working directory
WORKDIR /workspace

# Copy repository files
COPY . /workspace/

# Install PyTorch with CUDA 11.8 support
RUN pip install --no-cache-dir torch==2.1.0 torchvision==0.16.0 torchaudio==2.1.0 --index-url https://download.pytorch.org/whl/cu118

# Install Python dependencies (core packages first)
RUN pip install --no-cache-dir \
    accelerate \
    transformers \
    diffusers \
    pytorch_lightning \
    einops \
    packaging \
    omegaconf \
    scipy \
    peft

# Install image and video processing dependencies
RUN pip install --no-cache-dir \
    opencv-python \
    opencv-python-headless \
    av \
    imageio \
    imageio-ffmpeg \
    moviepy \
    decord

# Install reward model and training dependencies
RUN pip install --no-cache-dir \
    open_clip_torch==2.24.0 \
    hpsv2 \
    image-reward \
    bitsandbytes \
    langdetect \
    kornia

# Install data loading dependencies
RUN pip install --no-cache-dir \
    webdataset \
    torchdata==0.8.0

# Install LoRA dependencies
RUN pip install --no-cache-dir \
    loralib

# Install wandb for logging
RUN pip install --no-cache-dir wandb

# Install gradio for demo
RUN pip install --no-cache-dir gradio==3.48.0

# Install OpenAI CLIP
RUN pip install --no-cache-dir git+https://github.com/openai/CLIP.git

# Install flash-attention and related modules
RUN pip install --no-cache-dir flash-attn --no-build-isolation || echo "flash-attn installation failed, continuing..." && \
    git clone https://github.com/Dao-AILab/flash-attention.git /tmp/flash-attention && \
    cd /tmp/flash-attention && \
    (pip install --no-cache-dir csrc/fused_dense_lib csrc/layer_norm || echo "fused_dense_lib/layer_norm installation failed, continuing...") && \
    cd / && rm -rf /tmp/flash-attention

# Install xformers
RUN pip install --no-cache-dir xformers || echo "xformers installation failed, continuing..."

# Create model cache directory
RUN mkdir -p /workspace/model_cache

# Create dataset mount point (to be mounted from host)
RUN mkdir -p /dataset

# Set default command
CMD ["/bin/bash"]
