# Plagiarism Detector

A comprehensive web-based plagiarism detection system that analyzes documents for textual, semantic, and structural similarities using advanced AI/ML techniques.

## 🎯 Features

### Multi-Format Support
- **Document Formats**: PDF, DOCX, DOC, PPTX, PPT, TXT, MD, HTML
- **Image Files**: PNG, JPG, JPEG, TIFF, BMP, GIF (with OCR)
- **Source Code**: Python, Java, C++, C, JavaScript
- **Archives**: ZIP, RAR, 7Z extraction support

### Advanced Detection Methods
- **Jaccard Similarity**: Set-based text similarity using MinHash
- **Semantic Similarity**: Deep learning-based similarity using SentenceTransformers
- **Layout Fingerprinting**: Document structure and formatting comparison
- **Image Hashing**: Visual content similarity detection
- **Code AST Analysis**: Abstract Syntax Tree comparison for source code
- **OCR Integration**: Text extraction from images using Tesseract

### Key Capabilities
- ✅ Batch file upload and processing
- ✅ Multi-file comparison network visualization
- ✅ Comprehensive similarity reports
- ✅ Suspicious passage highlighting
- ✅ Detailed analytics dashboard
- ✅ Submission history tracking
- ✅ Database persistence (SQLite)
- ✅ Language detection
- ✅ Error handling with user-friendly messages

## 📋 Requirements

### System Requirements
- Python 3.8 or higher
- Windows / Linux / macOS
- 4GB RAM minimum (8GB recommended for batch processing)
- 1GB free disk space

### Python Dependencies
See `requirements.txt`:
- Flask 2.2.5
- Flask-SQLAlchemy 3.0.5
- sentence-transformers 2.2.2
- datasketch 1.5.4
- pytesseract 0.3.10
- pdfplumber 0.9.0
- python-docx 0.8.11
- python-pptx 0.6.21
- opencv-python 4.8.0.74
- PIL (Pillow) 10.0.0
- And more (see requirements.txt)

### External Dependencies
- **Tesseract OCR**: Required for image text extraction
  - Windows: Download from https://github.com/UB-Mannheim/tesseract/wiki
  - Linux: `sudo apt-get install tesseract-ocr`
  - macOS: `brew install tesseract`

## 🚀 Installation

### Step 1: Clone the Repository
```bash
git clone <your-repo-url>
cd plagiarism_detector
```

### Step 2: Create Virtual Environment
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# Linux/macOS
python3 -m venv venv
source venv/bin/activate
```

### Step 3: Install Python Dependencies
```bash
pip install -r requirements.txt
```

### Step 4: Install Tesseract OCR
**Windows:**
1. Download installer from: https://github.com/UB-Mannheim/tesseract/wiki
2. Run the installer (e.g., `tesseract-ocr-w64-setup-v5.x.x.exe`)
3. Note the installation path (default: `C:\Program Files\Tesseract-OCR`)

**Linux:**
```bash
sudo apt-get update
sudo apt-get install tesseract-ocr
```

**macOS:**
```bash
brew install tesseract
```

### Step 5: Configure Tesseract Path (if needed)
If Tesseract is not in your system PATH, update the path in the code:

In `extract.py`, add before importing pytesseract:
```python
import pytesseract
pytesseract.pytesseract.pytesseract_cmd = r'C:\Program Files\Tesseract-OCR\tesseract.exe'  # Windows
# pytesseract.pytesseract.pytesseract_cmd = '/usr/bin/tesseract'  # Linux
```

## 💻 How to Run

### Start the Application
```bash
# Activate virtual environment first (if not already activated)
# Windows: venv\Scripts\activate
# Linux/macOS: source venv/bin/activate

# Run the Flask application
python app.py
```

### Access the Web Interface
1. Open your browser
2. Navigate to: `http://localhost:5000`
3. You should see the plagiarism detector dashboard

### Default Configuration
- **Host**: localhost (127.0.0.1)
- **Port**: 5000
- **Debug Mode**: Enabled (auto-reload on file changes)
- **Database**: SQLite (`database.db`)
- **Upload Folder**: `./uploads`
- **Vector Cache**: `./vectors`

## 📖 Usage Guide

### Upload Files
1. Click the upload area or drag-and-drop files
2. Select multiple documents to compare
3. Click "Upload and Analyze"
4. Wait for processing to complete

### View Results
- **Dashboard**: See overall statistics and recent uploads
- **Results Page**: View similarity scores between document pairs
- **Network Visualization**: See connections between similar documents
- **Detailed Report**: Examine matched passages and evidence

### File Format Support
| Format | Support | Notes |
|--------|---------|-------|
| PDF | ✅ | Text, images, and layout extraction |
| DOCX | ✅ | Full formatting support |
| PPTX | ✅ | Slide content extraction |
| TXT | ✅ | Plain text files |
| Images | ✅ | PNG, JPG, TIFF with OCR |
| Source Code | ✅ | Python, Java, C++, JavaScript |
| Archives | ✅ | ZIP, RAR, 7Z extraction |

## 📁 Project Structure

```
plagiarism_detector/
├── app.py                 # Main Flask application
├── models.py              # Database models
├── extract.py             # File extraction and text mining
├── similarity.py          # Similarity computation engines
├── plagiarism_search.py   # Search algorithms (placeholder)
├── requirements.txt       # Python dependencies
├── __init__.py            # Package initialization
├── database.db            # SQLite database (auto-created)
├── templates/             # HTML templates
│   ├── index.html         # Upload interface
│   ├── dashboard.html     # Statistics dashboard
│   ├── results.html       # Comparison results
│   ├── compare.html       # Detailed comparison
│   ├── network.html       # Network visualization
│   ├── 404.html           # Error pages
│   └── 500.html
├── static/                # Frontend assets
│   ├── style.css          # Styling
│   └── script.js          # JavaScript functionality
├── uploads/               # User uploaded files
├── vectors/               # Cached semantic vectors
└── instance/              # Flask instance folder
```

## 🔧 Configuration

### Edit Configuration in `app.py`
```python
app.config['SECRET_KEY'] = 'your-secret-key-here-change-in-production'
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///database.db'
app.config['MAX_CONTENT_LENGTH'] = 100 * 1024 * 1024  # 100MB max file
app.config['UPLOAD_FOLDER'] = 'uploads'
```

### Key Parameters
- **SECRET_KEY**: Change this for production
- **MAX_CONTENT_LENGTH**: Maximum file upload size
- **UPLOAD_FOLDER**: Where uploaded files are stored
- **SQLALCHEMY_DATABASE_URI**: Database connection string

## 🧠 How Plagiarism Detection Works

### 1. Text Extraction
- Reads content from multiple file formats
- Extracts text, metadata, images, and layout information
- Detects document language

### 2. Preprocessing
- Cleans and normalizes text
- Removes special characters and extra whitespace
- Tokenizes content

### 3. Fingerprinting
- **MinHash**: Fast similarity approximation
- **Semantic Vectors**: Deep learning embeddings
- **Layout Fingerprints**: Document structure hashing

### 4. Comparison
- Computes multiple similarity metrics:
  - Jaccard Similarity (token-based)
  - Semantic Similarity (meaning-based)
  - Layout Similarity (structure-based)
  - Image Similarity (visual-based)
  - Code Similarity (AST-based)

### 5. Scoring
- Combines multiple metrics into overall score
- Highlights matched passages
- Provides detailed evidence report

## 📊 Output Examples

### Similarity Score Components
```json
{
  "jaccard_similarity": 0.75,
  "semantic_similarity": 0.82,
  "layout_similarity": 0.60,
  "image_similarity": 0.45,
  "code_similarity": 0.0,
  "overall_score": 0.72
}
```

### Matched Passages
- Side-by-side comparison of similar text segments
- Percentage match calculation
- Source identification

## 🐛 Troubleshooting

### Issue: ModuleNotFoundError
**Solution**: Ensure all dependencies are installed
```bash
pip install -r requirements.txt
```

### Issue: Tesseract not found
**Solution**: Install Tesseract and add to PATH or configure in code
```python
pytesseract.pytesseract.pytesseract_cmd = r'C:\Program Files\Tesseract-OCR\tesseract.exe'
```

### Issue: Database locked or corrupted
**Solution**: Delete `database.db` and restart the application
```bash
rm database.db  # or del database.db on Windows
python app.py
```

### Issue: Port 5000 already in use
**Solution**: Change port in `app.py`
```python
if __name__ == '__main__':
    app.run(debug=True, port=5001)
```

### Issue: Out of memory for large files
**Solution**: Increase RAM or process files individually

## 🔐 Security Considerations

- Change `SECRET_KEY` for production deployment
- Implement authentication for sensitive deployments
- Use HTTPS in production
- Validate and sanitize all file uploads
- Set appropriate file size limits
- Use environment variables for sensitive config
- Implement rate limiting for production

## 🚀 Deployment

### Production Setup (Gunicorn + Nginx)
```bash
pip install gunicorn
gunicorn -w 4 -b 0.0.0.0:8000 app:app
```

### Using Docker (Optional)
Create a `Dockerfile` for containerized deployment.

### Environment Variables
```bash
export FLASK_ENV=production
export SECRET_KEY=your-secure-key-here
export DATABASE_URL=your-database-url
```

## 📈 Performance Tips

1. **Batch Processing**: Upload multiple files for better processing efficiency
2. **File Size**: Keep individual files under 50MB for optimal performance
3. **Caching**: Semantic vectors are cached automatically
4. **Database**: Use PostgreSQL for large deployments instead of SQLite

## 🤝 Contributing

Contributions are welcome! Areas for improvement:
- Support for more file formats
- Enhanced visualization options
- Machine learning model improvements
- Performance optimization
- Additional similarity metrics

## 📝 License

This project is provided as-is for academic and commercial use.

## 📞 Support & Contact

For issues, questions, or feature requests, please open an issue in the repository.

## 🙏 Acknowledgments

- Sentence Transformers for semantic similarity
- DataSketch for MinHash implementation
- PyTesseract for OCR capabilities
- Flask community for the web framework

---

**Version**: 1.0.0  
**Last Updated**: January 2026  
**Status**: Active Development
