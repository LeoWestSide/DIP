# Seatbelt Detection – Digital Image Processing

Final term project for the **Digital Image Processing** course: detecting whether a person in an image is wearing a seatbelt, using classical image processing techniques with **Python** and **OpenCV**.

> This repository is a fork of [TriDung2802/DIP](https://github.com/TriDung2802/DIP). [Describe your contribution here, e.g. "I worked on the preprocessing and edge-detection stages and the evaluation scripts."]


## Pipeline

<!-- Edit to match what the code really does -->
1. **Input**: image from `original_img/`
2. **Preprocessing**: [e.g. resize, grayscale, noise reduction (Gaussian/median blur)]
3. **Region of interest**: [e.g. locate driver / upper body area]
4. **Feature extraction**: [e.g. edge detection (Canny), Hough line transform, morphology]
5. **Decision**: [e.g. diagonal line detected → seatbelt, otherwise no seatbelt]
6. **Output**: annotated image / label

## Repository Structure

```
DIP/
├── SeatBelt/        # [seatbelt detection code]
├── dip_source/      # [image processing source modules]
├── seatbelt-ai/     # [AI-based part / experiments, if any]
├── original_img/    # Input images
├── test/            # [test images or test scripts]
└── README.md
```

## Tech Stack

- Python 3
- OpenCV
- NumPy
- [Other libraries you import]

## Getting Started

```bash
git clone https://github.com/LeoWestSide/DIP.git
cd DIP

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install opencv-python numpy # [add other packages]
```

### Run

```bash
python [main_file].py --image original_img/[sample].jpg
```
<!-- Replace with the real command -->


## Limitations

- sensitive to lighting, dark clothing similar to the belt, camera angle

## Authors

- Ngo Tran Ngan Do – [GitHub](https://github.com/LeoWestSide)
- Cao Do Tri Dung - [Github](https://github.con/TriDung2802)
- Nguyen Cong Dai Loc - [Github](https://github.com/LocSoDa1204)

## Acknowledgements

Digital Image Processing course, HCMC University of Technology and Education (HCMUTE).
