# Face Recognition System

A real-time facial recognition application that detects and identifies faces in a video stream using deep learning and computer vision techniques.

## Problem Statement

The challenge of accurately identifying individuals in real-time video streams is significant. This project addresses the need for a robust, efficient face recognition system that can:
- Detect faces in video frames with high accuracy
- Match detected faces against a reference database of known individuals
- Operate in real-time on standard hardware with a webcam
- Provide confidence scores for face matching

## Features

- ✅ **Real-time Face Detection**: Detects faces in live video stream from webcam
- ✅ **Face Encoding**: Generates and stores face encodings for reference images
- ✅ **Accurate Face Matching**: Compares live faces against known face database
- ✅ **Confidence Scoring**: Displays confidence percentage for matched faces
- ✅ **Visual Feedback**: Draws bounding boxes and labels on detected faces
  - **Green boxes**: Known faces with confidence score
  - **Red boxes**: Unknown faces
- ✅ **Easy Setup**: Simple folder-based configuration for adding new faces
- ✅ **Lightweight & Fast**: Optimized for real-time performance

## Tech Stack

- **Python 3.7+**
- **OpenCV (cv2)**: Video capture and image processing
- **face_recognition**: Deep learning-based face detection and encoding
- **NumPy**: Numerical computations
- **pickle**: Serialization for storing face encodings

## Installation

### Prerequisites

- Python 3.7 or higher
- A webcam connected to your computer
- pip (Python package manager)

### Step-by-Step Installation

1. **Clone the repository** (or download the project):
   ```bash
   git clone https://github.com/your-username/Face-Recognition-main.git
   cd Face-Recognition-main
   ```

2. **Create a virtual environment** (recommended):
   ```bash
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```
   
   Or install manually:
   ```bash
   pip install opencv-python face_recognition numpy
   ```

4. **Prepare reference images**:
   - Create a folder named `faces` in the project root directory
   - Add image files (.jpg, .png, etc.) of people you want to recognize
   - Name each image file without extension will be used as the person's name:
     ```
     faces/
     ├── John.jpg
     ├── Alice.png
     └── Bob.jpg
     ```

## Usage

### Step 1: Generate Face Encodings

Before running the face recognition system, you need to generate encodings for your reference images:

```bash
python EncodeGenerator.py
```

This script will:
- Read all images from the `faces` folder
- Extract facial features and create encodings
- Save encodings to `EncodeFile.p`

**Output:**
```
['John', 'Alice', 'Bob']
Encoding Started...
Encoding Complete
File Saved
```

### Step 2: Run Face Recognition

Run the real-time face recognition application:

```bash
python main.py
```

**Controls:**
- Press `q` to quit the application

**What you'll see:**
- A window displaying your live webcam feed
- Green boxes with names and confidence scores for recognized faces
- Red boxes labeled "Unknown" for unrecognized faces

## Project Structure

```
Face-Recognition-main/
├── main.py                 # Real-time face recognition application
├── EncodeGenerator.py      # Generate face encodings from reference images
├── EncodeFile.p            # Serialized face encodings (generated after running EncodeGenerator.py)
├── faces/                  # Reference images folder (create this folder)
│   ├── John.jpg
│   ├── Alice.png
│   └── Bob.jpg
├── requirements.txt        # Python dependencies
├── README.md              # Project documentation
└── LICENSE                # Apache License 2.0
```

## Example Output

When running `main.py`:

- **Known Face Detection**: Shows a green bounding box with the person's name and confidence percentage
  ```
  [John (95.67%)]
  ```

- **Unknown Face Detection**: Shows a red bounding box labeled "Unknown"
  ```
  [Unknown]
  ```

- **Multiple Faces**: Simultaneously detects and labels multiple faces in the frame

## How It Works

1. **Encoding Phase** (EncodeGenerator.py):
   - Images are loaded from the `faces` folder
   - Each image is converted to RGB color space
   - Deep learning model extracts 128-dimensional face encodings
   - Encodings are stored with corresponding names

2. **Recognition Phase** (main.py):
   - Captures video frames from webcam
   - Detects faces in each frame
   - Generates encodings for detected faces
   - Compares encodings against known faces database
   - Calculates face distance (lower = more similar)
   - Matches faces if distance < 0.6 threshold
   - Draws results on frame and displays

## Configuration Parameters

In `main.py`, you can adjust:

- **Face Distance Threshold** (line 33): `faceDistance[matchIndex] < 0.6`
  - Lower values = stricter matching
  - Default 0.6 works well for most cases

- **Frame Resize Scale** (line 18): `0.25, 0.25`
  - Smaller values = faster processing but lower accuracy
  - Adjust based on your hardware capabilities

- **Font Scale** (line 37): `0.9`
  - Adjust label size on output

## Requirements

See [requirements.txt](requirements.txt) for complete list:

- opencv-python >= 4.5.0
- face-recognition >= 1.3.0
- numpy >= 1.19.0

## Future Improvements

- [ ] Add support for video file input (not just webcam)
- [ ] Implement face recognition with mask detection
- [ ] Add database backend for storing recognized faces and timestamps
- [ ] Create GUI interface for easier management
- [ ] Add batch processing for multiple images
- [ ] Implement face clustering for unknown faces
- [ ] Add logging and statistics tracking
- [ ] Support for multiple camera streams
- [ ] GPU acceleration for faster processing
- [ ] API endpoint for integration with other applications
- [ ] Add authentication and security features
- [ ] Implement face expression recognition

## Troubleshooting

| Issue | Solution |
|-------|----------|
| **No faces detected** | Ensure good lighting, clear view of face, and proper image quality |
| **Slow performance** | Reduce frame size or skip frames; consider GPU acceleration |
| **High false positives** | Increase distance threshold in main.py (line 33) |
| **Encoding errors** | Check image format and ensure faces are clearly visible in reference images |
| **Webcam not found** | Verify webcam is connected; try changing camera index (default is 0) |

## Limitations

- Works best with frontal face poses
- Requires clear, well-lit images
- Performance depends on hardware capabilities
- Single webcam input in current version
- Requires manual setup of reference images

## Authors

**Swapnil Motkar**  
MIT WORLD PEACE UNIVERSITY  
📧 Email: motkarswapnil@gmail.com 

**Om Patni**
MIT WORLD PEACE UNIVERSITY
📧 Email: ompatni1908@gmail.com

**Pranav Mode**
MIT WORLD PEACE UNIVERSITY
📧 Email: pranav16mode@gmail.com

**Sakshi Naikwade**
MIT WORLD PEACE UNIVERSITY
📧 Email: sakshinaikwade18@gmail.com

**Student Project**
- Course: Artificial Intelligence with applications
- Institution: College Academics
- Date: 2026

## License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.

## References

- [face_recognition Library](https://github.com/ageitgey/face_recognition)
- [OpenCV Documentation](https://docs.opencv.org/)
- [Deep Learning for Face Recognition](https://en.wikipedia.org/wiki/Facial_recognition_system)

## Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page.

## Support

For questions or issues, please create an issue in the repository or contact the author.

---

**Built with ❤️ using Python, OpenCV, and face_recognition library**
