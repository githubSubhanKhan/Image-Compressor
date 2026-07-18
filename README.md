# Image Size Compressor (< 1 MB)

A simple Python utility that compresses images to **less than 1 MB** while preserving the highest possible visual quality. The script intelligently reduces JPEG quality first and only resizes the image if necessary.

Designed to run seamlessly on **Google Colab**.

## Features

- Compresses images to under **1 MB**
- Preserves image quality as much as possible
- Automatically converts PNG/RGBA images to JPEG
- Uses JPEG optimization for better compression
- Only reduces image resolution when required
- Downloads the compressed image automatically in Google Colab

## How It Works

The compression process follows these steps:

1. Upload an image.
2. Convert the image to RGB (if needed).
3. Save it as JPEG with high quality (starting at 95).
4. Check whether the file size is below 1 MB.
5. If not:
   - Gradually reduce JPEG quality.
   - Resize the image only if lowering quality is insufficient.
6. Download the final compressed image.

This approach ensures minimal quality loss while meeting the target file size.

## Requirements

Install the required dependency:

```bash
pip install pillow
```

Google Colab already supports file upload/download using:

- `google.colab.files`
- `Pillow`

## Usage

1. Open the notebook in Google Colab.
2. Run the script.
3. Upload your image when prompted.
4. Wait for the compression process to finish.
5. The compressed image will automatically download.

## Output

The script displays:

- Final image size
- JPEG quality used
- Scaling factor applied (if any)

Example:

```
Final size: 842.31 KB
Quality: 90
Scale: 1.00
```

## Project Structure

```
.
├── image_compressor.py
└── README.md
```

## Technologies Used

- Python 3
- Pillow (PIL)
- Google Colab

## Future Improvements

- Batch image compression
- Support for multiple output formats (PNG, WebP, AVIF)
- User-defined target file size
- Drag-and-drop interface
- Desktop GUI using Tkinter or PyQt
- Web application using Flask or FastAPI

## License

This project is open source and available under the MIT License.
