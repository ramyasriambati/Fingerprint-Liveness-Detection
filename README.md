# Fingerprint Liveness Detection

An academic Python desktop prototype exploring fingerprint presentation attack detection using a convolutional neural network (CNN).

## Features
- Tkinter interface for dataset selection, cached feature inspection, model loading, image prediction and training history plots.
- OpenCV image resizing and normalization for inference (64 × 64 RGB-sized, three-channel input; OpenCV actually reads BGR).
- Separate K-means feature extraction experiment in `test.py` (128 × 128 images, six clusters).

## Repository structure
```
liveness-detection.py   # Original GUI prototype
test.py                 # Original feature extraction experiment
requirements.txt        # Candidate dependencies, not validated
.gitignore              # Excludes private data and generated artifacts
```

## Setup (legacy prototype)
The supplied model metadata identifies Keras 2.3.1 with TensorFlow backend. A compatible legacy Python environment is needed; modern Keras is not a drop-in replacement. The requirements file is an inventory, not a verified lockfile. Use an isolated environment; do not downgrade your system Python.

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux/macOS: source .venv/bin/activate
python -m pip install -r requirements.txt
python liveness-detection.py
```

The GUI also requires Tkinter and a graphical desktop. The original archive contains local model files under `model/` (model.json, model_weights.h5, features.txt.npy, labels.txt.npy, history.pckl), plus `dataset/Fake/`, `dataset/Live/` and `testing/`. These are deliberately excluded from this public package pending permission and provenance checks. Keep them privately and restore only trusted, authorized files locally. Never load an untrusted pickle.

## Intended workflow
1. Select dataset folder (the current GUI only displays its path).
2. Inspect cached features with Image Preprocessing.
3. Load the existing CNN using Generate CNN Model.
4. Select a test image and view the predicted label.
5. View saved training accuracy/loss history.

## Known limitations and verification status
- Both Python scripts pass syntax parsing; end-to-end execution was not verified (TensorFlow unavailable in the review environment).
- Saved CNN has four output units, but GUI maps class 0 to Fake and all other classes to Live. Class mapping is unverified; predictions should not be relied on.
- Training fallback has undefined training variables, incompatible input dimensions and a one-unit softmax with categorical cross-entropy. Retraining is not currently supported reliably.
- K-means cached features do not match the CNN image input shape. Dataset selection does not drive preprocessing.
- Legacy Keras imports and private prediction method require migration. GUI heading and default test folder also need correction. Original batch launcher points to an unrelated script and is omitted.
- No independently verified accuracy or security claims. Not suitable for production biometric authentication.

## Data and attribution
Fingerprint images and derived features are not distributed here. Confirm dataset, model and source-code redistribution rights and acknowledge original contributors before making the repository public. No license is asserted by this package.
