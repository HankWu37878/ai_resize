# Intelligent Object Placement and Resizing Pipeline

A sophisticated AI-powered pipeline that intelligently places objects into environment images with realistic sizing and positioning. The system combines state-of-the-art computer vision models with Gemini AI for contextual understanding.

## 🚀 Features

### Core Pipeline
1. **Object Detection**: YOLO + SAM for accurate object detection and segmentation
2. **Depth Estimation**: MiDaS for understanding spatial relationships
3. **Interactive Selection**: User-friendly point selection with visual feedback
4. **AI Analysis**: Gemini AI for intelligent placement evaluation and sizing
5. **Smart Composition**: Advanced image blending and composition techniques

### Key Capabilities
- **Context-Aware Sizing**: Automatically determines appropriate object scale based on scene context
- **Depth Understanding**: Uses depth information for realistic spatial placement
- **Object Recognition**: Identifies and uses existing objects as size references
- **Interactive Visualization**: Real-time feedback during point selection
- **Comprehensive Output**: Saves all intermediate results and analysis

## 📦 Installation

### Prerequisites
- Python 3.8+
- CUDA-capable GPU (recommended for faster inference)

### Setup
```bash
# Clone the repository
git clone <repository-url>
cd object-placement-pipeline

# Install dependencies
pip install -r requirements.txt

# Install SAM (Segment Anything)
pip install git+https://github.com/facebookresearch/segment-anything.git
```

### Gemini API Key
1. Get your API key from [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Create `data/api_key.txt` and paste your key

## 🗂️ Project Structure

```
project/
├── main.py                 # Main entry point
├── requirements.txt        # Dependencies
├── README.md              # This file
├── src/                   # Source modules
│   ├── __init__.py
│   ├── config.py          # Configuration management
│   ├── image_loader.py    # Image loading and preprocessing
│   ├── object_detector.py # YOLO + SAM detection
│   ├── depth_estimator.py # MiDaS depth estimation
│   ├── point_selector.py  # Interactive point selection
│   ├── gemini_analyzer.py # Gemini AI analysis
│   ├── image_compositor.py # Image composition
│   └── results_saver.py   # Results organization
└── data/                  # Input/output directory
    ├── api_key.txt        # Your Gemini API key
    ├── env.jpg/png        # Environment image
    ├── obj.jpg/png        # Object to place
    └── output/            # Generated results
```

## 🎯 Usage

### Basic Usage
1. **Prepare Images**:
   ```bash
   mkdir -p data
   # Copy your environment image as data/env.jpg (or .png)
   # Copy your object image as data/obj.jpg (or .png)
   # Add your Gemini API key to data/api_key.txt
   ```

2. **Run Pipeline**:
   ```bash
   python main.py
   ```

3. **Follow the Interactive Process**:
   - Pipeline will detect objects and estimate depth
   - Interactive window opens for point selection
   - Click on environment image to choose placement location
   - Gemini AI analyzes and determines optimal sizing
   - Results saved to `data/output/`

### Expected Input Files
- `data/env.jpg` or `data/environment.png` - Environment/background image
- `data/obj.jpg` or `data/object.png` - Object to be placed
- `data/api_key.txt` - Your Gemini API key

## 📊 Pipeline Stages

### Stage 1: Object Detection
- **YOLO**: Detects objects with bounding boxes and classifications
- **SAM**: Generates precise segmentation masks for detected objects
- **Output**: Annotated objects with location and depth information

### Stage 2: Depth Estimation
- **MiDaS**: Generates depth map of the environment
- **Analysis**: Categorizes regions as foreground/midground/background
- **Context**: Provides depth information for placement decisions

### Stage 3: Interactive Selection
- **Visualization**: Shows detected objects and optional depth overlay
- **Selection**: User clicks to choose placement location
- **Feedback**: Real-time coordinate and depth information

### Stage 4: AI Analysis (Gemini)
- **Environment Analysis**: Understands scene type, surfaces, perspective
- **Object Analysis**: Identifies object type and typical dimensions
- **Placement Logic**: Evaluates if placement makes sense
- **Size Calculation**: Determines optimal scale using context clues

### Stage 5: Composition
- **Smart Blending**: Handles transparency and background removal
- **Shadow Generation**: Adds realistic shadows when appropriate
- **Quality Enhancement**: Edge softening and lighting adjustment

## 📈 Output Files

The pipeline generates comprehensive outputs in `data/output/`:

### Core Results
- `composite_result.png` - Final image with object placed
- `resized_object.png` - The scaled object used in composition

### Analysis & Metadata
- `analysis_result.json` - Complete AI analysis results
- `summary_report.txt` - Human-readable summary
- `selected_coordinates.txt` - Placement coordinates

### Debugging & Visualization
- `detected_objects.json` - Object detection results
- `detection_visualization.png` - Objects highlighted with bounding boxes
- `marked_environment.png` - Environment with placement point marked
- `depth_map.png` - Colorized depth visualization
- `depth_data.npy` - Raw depth map data

## ⚙️ Configuration

Edit `src/config.py` to customize:

```python
# Model configurations
self.yolo_model_size = "yolov8n"  # yolov8n, yolov8s, yolov8m, yolov8l, yolov8x
self.sam_model_type = "vit_b"     # vit_b, vit_l, vit_h
self.midas_model_type = "MiDaS_small"  # MiDaS_small, MiDaS, DPT_Large

# Detection thresholds
self.yolo_confidence_threshold = 0.5
self.sam_mask_threshold = 0.5

# Display settings
self.max_display_width = 1024
self.max_display_height = 768
```

## 🧠 How It Works

### Intelligence Behind Sizing
The system uses multiple contextual clues for intelligent sizing:

1. **Reference Objects**: Uses detected objects (people, furniture, etc.) as size references
2. **Depth Information**: Considers distance from camera for perspective scaling  
3. **Scene Context**: Understands environment type and typical object relationships
4. **Physics Logic**: Evaluates realistic proportions and placement logic

### Multi-Stage Analysis
- **Stage 1**: Environment understanding (surfaces, perspective, context)
- **Stage 2**: Object characterization (type, typical dimensions, orientation)
- **Stage 3**: Placement evaluation (logic, appropriateness, concerns)
- **Stage 4**: Size calculation (scale factor with confidence score)

## 🔧 Troubleshooting

### Common Issues

1. **CUDA Out of Memory**:
   ```python
   # In config.py, use smaller models:
   self.yolo_model_size = "yolov8n"  # Smallest YOLO model
   self.midas_model_type = "MiDaS_small"  # Smallest MiDaS model
   ```

2. **Missing Dependencies**:
   ```bash
   # Install SAM manually
   pip install git+https://github.com/facebookresearch/segment-anything.git
   
   # For MiDaS
   pip install timm
   ```

3. **API Key Issues**:
   - Ensure `data/api_key.txt` contains only your API key (no extra spaces/newlines)
   - Verify API key is active at [Google AI Studio](https://makersuite.google.com/)

4. **Model Download Issues**:
   - Models are auto-downloaded on first run
   - Check internet connection and disk space
   - Models cached in `data/models_cache/`

## 🎨 Advanced Usage

### Custom Blend Modes
```python
# In image_compositor.py
composite = compositor.create_composite(
    environment_image, object_image, placement_point, 
    scale_factor, blend_mode='shadow'  # 'smart', 'shadow', 'simple'
)
```

### Batch Processing
The pipeline can be extended for batch processing multiple objects or environments.

### API Integration
Individual modules can be used independently for custom applications.

## 📝 Example Analysis Output

```json
{
  "environment": {
    "environment_type": "modern living room interior",
    "surface_type": "wooden coffee table",
    "perspective": "eye-level view with slight downward angle"
  },
  "object": {
    "object_name": "ceramic coffee mug",
    "typical_dimensions_cm": {"length": 10, "width": 8, "height": 9}
  },
  "sizing": {
    "recommended_scale": 0.75,
    "confidence": 0.85,
    "size_reasoning": "Based on nearby laptop (30cm) and coffee table scale"
  }
}
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- **YOLO**: Ultralytics for object detection
- **SAM**: Meta AI for segmentation
- **MiDaS**: Intel ISL for depth estimation  
- **Gemini**: Google for AI analysis
- **Community**: Open source computer vision community