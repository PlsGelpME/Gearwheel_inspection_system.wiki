Welcome to the Gearwheel_inspection_system wiki!
## Quick Start

### 1. Clone and install
```bash
git clone https://github.com/YOUR_USERNAME/gear-inspection-mv.git
cd gear-inspection-mv
pip install -r requirements.txt
```

### 2. Run the dashboard
```bash
python run_dashboard.py
```

### 3. Load a test image
Click **Load Files** in the dashboard.
Select any gear image from your images folder.
Select endface or sideprofile view and click **Capture & Inspect**.

### 4. Connect cameras (optional)
Install IP Webcam on two Android phones.
Tap **Start Server** on each phone.
Enter the IP addresses shown on each phone into the Cam 1 IP and Cam 2 IP fields.
Click **Connect**.

### 5. Calibrate
Measure your gear outer diameter with a caliper.
Note the tip diameter in pixels from the pipeline output.
Set `PX_PER_MM = tip_px / real_mm` in `gui/dashboard.py`.