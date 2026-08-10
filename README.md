ESP32-C3 News Ticker with Yellow/Blue OLED Display
Project Overview
This project turns your ESP32-C3 and 128x64 Yellow/Blue OLED display into a wireless news ticker that fetches and displays live headlines from BBC News (or any RSS feed). The display's hardware color zones are perfectly utilized - yellow top section for the header and blue bottom section for news content.

Features
Feature	Description
Live News Fetching	Automatically retrieves latest headlines from BBC News RSS feed
Dual-Color Display	Yellow header (rows 0-15) + Blue content area (rows 16-63)
Auto-Scrolling	Cycles through headlines every 5 seconds
Auto-Refresh	Updates news every 5 minutes automatically
Word Wrapping	Long headlines are properly wrapped and truncated with "..."
Status Indicators	Shows WiFi connection status and update progress
No API Key Required	Uses free RSS-to-JSON service
Hardware Requirements
Component	Specification
Microcontroller	ESP32-C3 (any variant)
Display	128x64 OLED with SSD1306 driver (Yellow/Blue)
Power	3.3V from ESP32-C3
Connections	I2C (SDA, SCL)
Wiring Diagram

ESP32-C3    →    OLED Display
──────────       ────────────
GPIO7            SDA
GPIO6            SCL
3.3V             VCC
GND              GND
Important: Your specific board uses SDA=GPIO7, SCL=GPIO6 (confirmed working)

Required Libraries
Install these in Arduino IDE (Sketch → Include Library → Manage Libraries):

Library	Purpose
Adafruit SSD1306	OLED display driver
Adafruit GFX Library	Graphics primitives for display
ArduinoJson	JSON parsing for news data
WiFi	Built-in - WiFi connectivity
HTTPClient	Built-in - HTTP requests
Code Structure



├── Hardware Configuration
│   ├── I2C Pins (SDA=7, SCL=6)
│   ├── Display Address (0x3C)
│   └── Color Zones (Yellow: rows 0-15, Blue: rows 16-63)
│
├── WiFi Setup
│   ├── Connect to network
│   └── Status display
│
├── News Fetching
│   ├── HTTP GET request
│   ├── JSON parsing
│   └── Store headlines (max 10)
│
├── Display Functions
│   ├── updateHeader() - Yellow zone
│   ├── showHeadline() - Blue zone
│   └── showStatus() - Status messages
│
└── Main Loop
    ├── Cycle through headlines (5s interval)
    ├── Auto-refresh (5 minutes)
    └── Error handling
 How It Works
1. Initialization

Wire.begin(I2C_SDA, I2C_SCL);  // SDA=7, SCL=6
display.begin(SSD1306_SWITCHCAPVCC, OLED_ADDR);
2. WiFi Connection
Connects to your specified WiFi network

Shows status in blue area

3. News Fetching

GET https://api.rss2json.com/v1/api.json?rss_url=https://feeds.bbci.co.uk/news/rss.xml
Parses JSON response

Extracts up to 10 headlines

Stores in headlines[] array

4. Display Update
Yellow Header (rows 0-15):


=== NEWS TICKER ===
3/10
Blue Content (rows 16-63):


Breaking news headline
wrapped to fit in
the blue zone with
auto word wrapping...
Customization Options
Change News Source

// BBC News
const char* newsURL = "https://api.rss2json.com/v1/api.json?rss_url=https://feeds.bbci.co.uk/news/rss.xml";

// CNN News
const char* newsURL = "https://api.rss2json.com/v1/api.json?rss_url=http://rss.cnn.com/rss/cnn_topstories.rss";

// TechCrunch
const char* newsURL = "https://api.rss2json.com/v1/api.json?rss_url=https://techcrunch.com/feed/";
Adjust Scrolling Speed

delay(5000);  // Change 5000 to desired milliseconds
Change Refresh Interval

if (millis() - lastFetch > 300000) {  // 300000ms = 5 minutes
Troubleshooting Guide
Problem	Solution
OLED not found	Check wiring, try OLED_ADDR = 0x3D
WiFi not connecting	Verify SSID/password, use 2.4GHz network
No news displayed	Check internet connection, try different RSS feed
Garbled display	Ensure I2C_SDA=7, I2C_SCL=6
Yellow/Blue reversed	Hardware limitation, code matches hardware layout
Memory Usage

Sketch uses: ~450KB (15% of 4MB)
Global variables: ~30KB (3% of 1.2MB)
Display Layout Reference

Row 0  ┌─────────────────────┐
       │ === NEWS TICKER === │ ← YELLOW ZONE (Rows 0-15)
Row 15 │  1/10             │
Row 16 ├─────────────────────┤ ← Color Boundary
       │ Breaking: Major     │
Row 28 │ earthquake hits     │ ← BLUE ZONE (Rows 16-63)
Row 40 │ California, tsunami │
Row 52 │ warning issued...   │
Row 63 └─────────────────────┘
 Notes
Hardware Color Limitation: The first 16 rows are permanently yellow and cannot be changed to blue

Free Service: Uses RSS2JSON (free tier - 1000 requests/day)

No API Key: Unlike NewsAPI, this solution requires no registration

Power Consumption: ~20mA when display active, ~5mA when sleeping

Auto-Refresh: Prevents stale news and handles connection issues

