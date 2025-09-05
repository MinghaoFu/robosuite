# Robomimic DINOv2 Setup Guide

## 1. Environment Setup
```bash
# Create conda environment
conda create -n wm310 python=3.10
conda activate wm310

# Install core packages
pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
pip install transformers==4.28.0 huggingface_hub==0.23.4
pip install scipy numpy Pillow opencv-python termcolor tqdm
```

## 2. Install MuJoCo 210
```bash
mkdir -p ~/.mujoco
cd ~/.mujoco
wget https://mujoco.org/download/mujoco210-linux-x86_64.tar.gz
tar -xzf mujoco210-linux-x86_64.tar.gz
rm mujoco210-linux-x86_64.tar.gz

# Install rendering dependencies
conda install -c conda-forge glew cmake
pip install egl_probe
```

## 3. Clone and Install Robomimic/Robosuite
```bash
cd ~/workspace
git clone https://github.com/ARISE-Initiative/robomimic.git
git clone https://github.com/ARISE-Initiative/robosuite.git

# Install in development mode
pip install -e robomimic/
pip install -e robosuite/
```

## 4. Download Robomimic Datasets
```bash
conda activate wm310
cd ~/workspace/robomimic

# Download all datasets (adjust --download_dir as needed)
python robomimic/scripts/download_datasets.py \
  --tasks all \
  --dataset_types all \
  --hdf5_types all \
  --download_dir /tmp/minghao
```

## 5. Environment Variables (add to ~/.bashrc)
```bash
export MUJOCO_PY_MUJOCO_PATH=~/.mujoco/mujoco210
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:~/.mujoco/mujoco210/bin:/usr/lib/nvidia
export PYTHONPATH=~/workspace/robomimic:$PYTHONPATH
```

## 6. Generate DINOv2-Compatible 384x384 Images
```bash
conda activate wm310
cd ~/workspace/robomimic

# Can PH (Proficient Human) - 200 demos
python robomimic/scripts/dataset_states_to_obs.py \
  --dataset /tmp/minghao/can/ph/demo_v15.hdf5 \
  --output_name image_384_v15.hdf5 --done_mode 2 \
  --camera_names agentview robot0_eye_in_hand \
  --camera_height 384 --camera_width 384

# Can MH (Multi Human) - 300 demos
python robomimic/scripts/dataset_states_to_obs.py \
  --dataset /tmp/minghao/can/mh/demo_v15.hdf5 \
  --output_name image_384_v15.hdf5 --done_mode 2 \
  --camera_names agentview robot0_eye_in_hand \
  --camera_height 384 --camera_width 384

# Can MG (Machine Generated) - 3900 demos
python robomimic/scripts/dataset_states_to_obs.py \
  --dataset /tmp/minghao/can/mg/demo_v15.hdf5 \
  --output_name image_384_v15.hdf5 --done_mode 2 \
  --camera_names agentview robot0_eye_in_hand \
  --camera_height 384 --camera_width 384
```

## Output Datasets
- Location: `/tmp/minghao/can/{ph,mh,mg}/image_384_v15.hdf5`
- Resolution: 384x384 (DINOv2-compatible)
- Cameras: agentview + robot0_eye_in_hand
- Task: PickPlaceCan robotic manipulation