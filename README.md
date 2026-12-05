# Image Color Quantization and Dithering
 
## Project Overview
 
This academic team project explores image color reduction using the Median Cut algorithm and Floyd–Steinberg dithering in Python.
 
The project focuses on comparing the effects of color quantization on image quality, visual appearance and file size.
 
## Project Objectives
 
- Reduce the number of colors in digital images.
- Compare quantization with and without dithering.
- Analyze visual differences at different color palette sizes.
- Evaluate image quality using quantitative metrics.
- Investigate the relationship between color reduction and file size.
 
## Technologies Used
 
- Python
- Pillow
- NumPy
- Matplotlib
- Scikit-image
 
## Implemented Methods
 
### Median Cut
 
A color quantization algorithm that reduces the number of colors in an image by creating a representative color palette.
 
### Floyd–Steinberg Dithering
 
An error diffusion technique used to improve the visual appearance of images with reduced color palettes.
 
## Experimental Analysis
 
The two methods are compared using four color palette sizes:
 
- 256 colors
- 64 colors
- 16 colors
- 8 colors
 
The evaluation includes:
 
- Mean Squared Error (MSE)
- Peak Signal-to-Noise Ratio (PSNR)
- Structural Similarity Index (SSIM)
- File size comparison
- Visual comparison
 
## Project Structure
 
- `main.py` – Python implementation
- `requirements.txt` – Required Python libraries
- `imagini/` – Input images (to be added)
- `rezultate_noi/` – Experimental results (to be added)
 
## Installation and Usage
 
Install the required dependencies:
 
```bash
pip install -r requirements.txt
```
 
Add input images to the `imagini` folder and run:
 
```bash
python main.py
```
 
## Project Status
 
**Ongoing Academic Team Project (2026–2027)**
 
The initial implementation and experimental testing have been completed. Further analysis and final documentation are in progress.
 
## Academic Context
 
- Technical University of Cluj-Napoca
- Faculty of Electronics, Telecommunications and Information Technology
- Master's Degree – Technologies, Systems and Applications for e-Activities
- Course: Multimedia Systems
