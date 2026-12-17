# Image Enhancer

Image Enhancer is a web application for improving the quality of images. A user uploads an image, adjusts the settings, compares the result with the original and downloads the enhanced image.

All enhancement is done with traditional image processing (OpenCV and Pillow). No AI or machine learning is used.

It was developed as a BS Computer Science final year project.

## Features

**Image enhancement**
- Upload JPG, JPEG, PNG and BMP images (up to 20 MB)
- Sliders for brightness, contrast, sharpness, noise reduction and color saturation
- Auto enhance, which checks the brightness and contrast of the image and adjusts it
- Preview of the original and the enhanced image before downloading
- Batch processing for more than one image
- Download of the enhanced image

**Users**
- Register and login
- The editor can also be used without an account
- Logged in users get a history page with their processed images
- Settings can be saved as presets

**Admin**
- Dashboard with system statistics
- System logs
- User management (activate, deactivate and delete users)

## Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Backend |
| Flask | Web framework |
| OpenCV | Image processing |
| Pillow | Image processing |
| NumPy | Image arrays |
| SQLite | Database |
| bcrypt | Password hashing |
| HTML, CSS, JavaScript | Frontend |

## Project Structure

```
Image-Enhancer/
├── app.py                  # Flask app and routes
├── config.py               # Settings
├── setup_db.py             # Creates the database tables and the admin account
├── requirements.txt
├── modules/
│   ├── auth.py             # Register, login and password hashing
│   ├── upload_handler.py   # Image upload
│   ├── validators.py       # File and parameter checks
│   ├── enhancer.py         # Image enhancement functions
│   ├── preview_generator.py
│   ├── history_manager.py  # History and presets
│   ├── admin_manager.py
│   └── db_handler.py       # Database helper functions
├── templates/              # HTML pages
├── static/                 # CSS and JavaScript
└── tools/
    └── generate_test_images.py
```

## How to Run

You need Python 3.8 or newer.

1. Clone the repository

```
git clone https://github.com/itz-abdullah/Image-Enhancer.git
cd Image-Enhancer
```

2. Create a virtual environment and activate it (Windows)

```
python -m venv venv
venv\Scripts\activate
```

3. Install the packages

```
pip install -r requirements.txt
```

4. Start the app

```
python app.py
```

5. Open http://127.0.0.1:5000 in your browser.

The database and the upload folders are created automatically the first time the app runs.

## Admin Account

The first run creates a default admin account:

| Username | Password |
|----------|----------|
| admin | admin123 |

This is only for testing. Change it if you use the project anywhere else.

## Enhancement Settings

| Setting | Range | Value for no change |
|---------|-------|---------------------|
| Brightness | 0.0 to 3.0 | 1.0 |
| Contrast | 0.0 to 3.0 | 1.0 |
| Sharpness | 0.0 to 5.0 | 1.0 |
| Noise reduction | 0 to 30 | 0 |
| Color saturation | 0.0 to 2.0 | 1.0 |

When auto enhance is on, it is used instead of the manual settings.

## Testing

There is a small script that creates 27 sample images (dark, bright, noisy, blurry, low contrast and different formats). Run it from the project folder:

```
python tools/generate_test_images.py
```

The images are saved in a `test_images` folder. Upload them in the editor to see how each setting works.

## Limitations

- The app runs with the Flask development server. It is meant for local use.
- Images are sent over plain HTTP when running locally. HTTPS needs a proper server setup.
- Uploaded images are kept in `static/uploads` and are not deleted automatically.
- There is no resolution upscaling. Only the settings listed above are available.

## Author

Abdullah Qaiser

[GitHub](https://github.com/itz-abdullah)
