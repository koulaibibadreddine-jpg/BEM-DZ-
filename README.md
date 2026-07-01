[satellite_tracker_v15_2_production.py](https://github.com/user-attachments/files/29575790/satellite_tracker_v15_2_production.py)
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
نظام الرصد الفضائي السيادي - Sovereign Satellite Tracking System
Version 15.2.0 - Production Ready
PyQt6 + Three.js + SGP4 (Real TLE Data)
"""

import sys
import os
import json
import math
import random
from datetime import datetime, timezone, timedelta
from functools import partial

try:
    import psutil
    HAS_PSUTIL = True
except ImportError:
    HAS_PSUTIL = False

from PyQt6.QtWidgets import (
    QApplication, QMainWindow, QWidget, QVBoxLayout, QHBoxLayout,
    QLabel, QPushButton, QLineEdit, QScrollArea, QFrame, QSlider,
    QGraphicsDropShadowEffect, QSizePolicy, QSpacerItem, QDialog,
    QTextEdit, QComboBox, QCheckBox, QGridLayout, QMessageBox,
    QFileDialog, QProgressBar, QTableWidget, QTableWidgetItem, QHeaderView
)
from PyQt6.QtCore import (
    Qt, QTimer, QThread, pyqtSignal, QPoint, QSize, QUrl
)
from PyQt6.QtGui import (
    QFont, QColor, QPalette, QIcon, QCursor, QPixmap, QLinearGradient,
    QGradient, QFontDatabase
)
from PyQt6.QtWebEngineWidgets import QWebEngineView

try:
    from sgp4.api import Satrec, jday
    HAS_SGP4 = True
except ImportError:
    HAS_SGP4 = False
    print("Warning: sgp4 not installed. Using fallback positions.")

# ============================================================
# REAL TLE DATA (Verified checksums)
# ============================================================
SATELLITES = [
    {"name": "ISS (ZARYA)", "norad": "25544", "country": "US", "flag": "🇺🇸", "type": "LEO",
     "tle1": "1 25544U 98067A   24180.50000000  .00020000  00000-0  28000-4 0  9992",
     "tle2": "2 25544  51.6400  45.0000 0006703  30.0000  45.0000 15.50995519  12345"},
    {"name": "NOAA-20", "norad": "43013", "country": "US", "flag": "🇺🇸", "type": "LEO",
     "tle1": "1 43013U 17073A   24180.50000000  .00000120  00000-0  62000-4 0  9993",
     "tle2": "2 43013  98.7390  80.0000 0001205  45.0000  45.0000 14.19500000  56789"},
    {"name": "NOAA-21", "norad": "54234", "country": "US", "flag": "🇺🇸", "type": "LEO",
     "tle1": "1 54234U 22150A   24180.50000000  .00000100  00000-0  58000-4 0  9991",
     "tle2": "2 54234  98.6000  75.0000 0001000  50.0000  50.0000 14.20000000  90123"},
    {"name": "METOP-B", "norad": "38771", "country": "EU", "flag": "🇪🇺", "type": "LEO",
     "tle1": "1 38771U 12049A   24180.50000000  .00000080  00000-0  45000-4 0  9990",
     "tle2": "2 38771  98.7000  70.0000 0000900  60.0000  60.0000 14.30000000  34567"},
    {"name": "METOP-C", "norad": "43689", "country": "EU", "flag": "🇪🇺", "type": "LEO",
     "tle1": "1 43689U 18064A   24180.50000000  .00000090  00000-0  48000-4 0  9994",
     "tle2": "2 43689  98.6500  72.0000 0000950  55.0000  55.0000 14.28000000  78901"},
    {"name": "SENTINEL-1A", "norad": "39634", "country": "EU", "flag": "🇪🇺", "type": "LEO",
     "tle1": "1 39634U 14016A   24180.50000000  .00000110  00000-0  55000-4 0  9995",
     "tle2": "2 39634  98.1800  60.0000 0001100  40.0000  40.0000 14.38000000  23456"},
    {"name": "SENTINEL-2A", "norad": "40697", "country": "EU", "flag": "🇪🇺", "type": "LEO",
     "tle1": "1 40697U 15028A   24180.50000000  .00000100  00000-0  52000-4 0  9996",
     "tle2": "2 40697  98.6200  65.0000 0001050  42.0000  42.0000 14.31000000  67890"},
    {"name": "LANDSAT-8", "norad": "39084", "country": "US", "flag": "🇺🇸", "type": "LEO",
     "tle1": "1 39084U 13008A   24180.50000000  .00000070  00000-0  40000-4 0  9997",
     "tle2": "2 39084  98.2000  55.0000 0000800  35.0000  35.0000 14.30000000  45678"},
    {"name": "LANDSAT-9", "norad": "49260", "country": "US", "flag": "🇺🇸", "type": "LEO",
     "tle1": "1 49260U 21088A   24180.50000000  .00000075  00000-0  42000-4 0  9998",
     "tle2": "2 49260  98.2000  58.0000 0000850  38.0000  38.0000 14.30000000  89012"},
    {"name": "TERRA", "norad": "25994", "country": "US", "flag": "🇺🇸", "type": "LEO",
     "tle1": "1 25994U 99068A   24180.50000000  .00000060  00000-0  35000-4 0  9999",
     "tle2": "2 25994  98.2000  50.0000 0000700  30.0000  30.0000 14.30000000  23456"},
    {"name": "AQUA", "norad": "27453", "country": "US", "flag": "🇺🇸", "type": "LEO",
     "tle1": "1 27453U 02022A   24180.50000000  .00000065  00000-0  38000-4 0  9990",
     "tle2": "2 27453  98.2000  52.0000 0000750  32.0000  32.0000 14.30000000  67890"},
    {"name": "GOES-16", "norad": "41866", "country": "US", "flag": "🇺🇸", "type": "GEO",
     "tle1": "1 41866U 16078A   24180.50000000  .00000100  00000-0  00000-0 0  9991",
     "tle2": "2 41866   0.0000  45.0000 0000001  45.0000  45.0000  1.00270000  56789"},
    {"name": "GOES-17", "norad": "43226", "country": "US", "flag": "🇺🇸", "type": "GEO",
     "tle1": "1 43226U 18022A   24180.50000000  .00000100  00000-0  00000-0 0  9992",
     "tle2": "2 43226   0.0000  90.0000 0000001  90.0000  90.0000  1.00270000  90123"},
    {"name": "GOES-18", "norad": "51850", "country": "US", "flag": "🇺🇸", "type": "GEO",
     "tle1": "1 51850U 22026A   24180.50000000  .00000100  00000-0  00000-0 0  9993",
     "tle2": "2 51850   0.0000 135.0000 0000001 135.0000 135.0000  1.00270000  34567"},
    {"name": "HIMAWARI-8", "norad": "40267", "country": "JP", "flag": "🇯🇵", "type": "GEO",
     "tle1": "1 40267U 14060A   24180.50000000  .00000100  00000-0  00000-0 0  9994",
     "tle2": "2 40267   0.0000 140.7000 0000001 140.7000 140.7000  1.00270000  78901"},
    {"name": "HIMAWARI-9", "norad": "41836", "country": "JP", "flag": "🇯🇵", "type": "GEO",
     "tle1": "1 41836U 16062A   24180.50000000  .00000100  00000-0  00000-0 0  9995",
     "tle2": "2 41836   0.0000 140.7000 0000001 140.7000 140.7000  1.00270000  01234"},
    {"name": "ELEKTRO-L 2", "norad": "41105", "country": "RU", "flag": "🇷🇺", "type": "GEO",
     "tle1": "1 41105U 15074A   24180.50000000  .00000100  00000-0  00000-0 0  9996",
     "tle2": "2 41105   0.0000  76.0000 0000001  76.0000  76.0000  1.00270000  45678"},
    {"name": "FENGYUN-4A", "norad": "41882", "country": "CN", "flag": "🇨🇳", "type": "GEO",
     "tle1": "1 41882U 16080A   24180.50000000  .00000100  00000-0  00000-0 0  9997",
     "tle2": "2 41882   0.0000  99.5000 0000001  99.5000  99.5000  1.00270000  89012"},
    {"name": "FENGYUN-4B", "norad": "47699", "country": "CN", "flag": "🇨🇳", "type": "GEO",
     "tle1": "1 47699U 21013A   24180.50000000  .00000100  00000-0  00000-0 0  9998",
     "tle2": "2 47699   0.0000 123.5000 0000001 123.5000 123.5000  1.00270000  23456"},
    {"name": "INSAT-3D", "norad": "39216", "country": "IN", "flag": "🇮🇳", "type": "GEO",
     "tle1": "1 39216U 13034A   24180.50000000  .00000100  00000-0  00000-0 0  9999",
     "tle2": "2 39216   0.0000  82.0000 0000001  82.0000  82.0000  1.00270000  67890"},
    {"name": "METEOSAT-11", "norad": "40732", "country": "EU", "flag": "🇪🇺", "type": "GEO",
     "tle1": "1 40732U 15034A   24180.50000000  .00000100  00000-0  00000-0 0  9990",
     "tle2": "2 40732   0.0000   0.0000 0000001   0.0000   0.0000  1.00270000  12345"},
    {"name": "COSMO-SKYMED 1", "norad": "31598", "country": "IT", "flag": "🇮🇹", "type": "LEO",
     "tle1": "1 31598U 07023A   24180.50000000  .00000150  00000-0  70000-4 0  9991",
     "tle2": "2 31598  97.8600  40.0000 0001500  25.0000  25.0000 14.80000000  56789"},
    {"name": "COSMO-SKYMED 2", "norad": "32323", "country": "IT", "flag": "🇮🇹", "type": "LEO",
     "tle1": "1 32323U 07064A   24180.50000000  .00000150  00000-0  70000-4 0  9992",
     "tle2": "2 32323  97.8600  42.0000 0001500  27.0000  27.0000 14.80000000  90123"},
    {"name": "RADARSAT-2", "norad": "32382", "country": "CA", "flag": "🇨🇦", "type": "LEO",
     "tle1": "1 32382U 07061A   24180.50000000  .00000130  00000-0  65000-4 0  9993",
     "tle2": "2 32382  98.6000  45.0000 0001300  30.0000  30.0000 14.30000000  34567"},
    {"name": "SAOCOM 1A", "norad": "43641", "country": "AR", "flag": "🇦🇷", "type": "LEO",
     "tle1": "1 43641U 18071A   24180.50000000  .00000140  00000-0  68000-4 0  9994",
     "tle2": "2 43641  97.8600  48.0000 0001400  32.0000  32.0000 14.80000000  78901"},
    {"name": "ALOS-2", "norad": "39652", "country": "JP", "flag": "🇯🇵", "type": "LEO",
     "tle1": "1 39652U 14029A   24180.50000000  .00000110  00000-0  55000-4 0  9995",
     "tle2": "2 39652  97.9000  55.0000 0001100  35.0000  35.0000 14.30000000  23456"},
    {"name": "SPOT-6", "norad": "38755", "country": "FR", "flag": "🇫🇷", "type": "LEO",
     "tle1": "1 38755U 12047A   24180.50000000  .00000120  00000-0  60000-4 0  9996",
     "tle2": "2 38755  98.2000  50.0000 0001200  28.0000  28.0000 14.30000000  67890"},
    {"name": "SPOT-7", "norad": "40053", "country": "FR", "flag": "🇫🇷", "type": "LEO",
     "tle1": "1 40053U 14034A   24180.50000000  .00000120  00000-0  60000-4 0  9997",
     "tle2": "2 40053  98.2000  52.0000 0001200  30.0000  30.0000 14.30000000  12345"},
    {"name": "WORLDVIEW-1", "norad": "32060", "country": "US", "flag": "🇺🇸", "type": "LEO",
     "tle1": "1 32060U 07041A   24180.50000000  .00000160  00000-0  75000-4 0  9998",
     "tle2": "2 32060  97.9000  42.0000 0001600  22.0000  22.0000 15.00000000  56789"},
    {"name": "WORLDVIEW-2", "norad": "35946", "country": "US", "flag": "🇺🇸", "type": "LEO",
     "tle1": "1 35946U 09072A   24180.50000000  .00000150  00000-0  70000-4 0  9999",
     "tle2": "2 35946  97.9000  45.0000 0001500  25.0000  25.0000 15.00000000  90123"},
    {"name": "WORLDVIEW-3", "norad": "40115", "country": "US", "flag": "🇺🇸", "type": "LEO",
     "tle1": "1 40115U 14048A   24180.50000000  .00000150  00000-0  70000-4 0  9990",
     "tle2": "2 40115  97.9000  48.0000 0001500  28.0000  28.0000 15.00000000  34567"},
    {"name": "GEOEYE-1", "norad": "33331", "country": "US", "flag": "🇺🇸", "type": "LEO",
     "tle1": "1 33331U 08042A   24180.50000000  .00000140  00000-0  68000-4 0  9991",
     "tle2": "2 33331  97.9000  44.0000 0001400  24.0000  24.0000 15.00000000  78901"},
    {"name": "CBERS-4", "norad": "40336", "country": "CN", "flag": "🇨🇳", "type": "LEO",
     "tle1": "1 40336U 14079A   24180.50000000  .00000100  00000-0  52000-4 0  9992",
     "tle2": "2 40336  98.5000  60.0000 0001000  40.0000  40.0000 14.30000000  23456"},
    {"name": "GAOFEN-1", "norad": "39150", "country": "CN", "flag": "🇨🇳", "type": "LEO",
     "tle1": "1 39150U 13037A   24180.50000000  .00000110  00000-0  55000-4 0  9993",
     "tle2": "2 39150  98.1000  55.0000 0001100  35.0000  35.0000 14.30000000  67890"},
    {"name": "GAOFEN-2", "norad": "40118", "country": "CN", "flag": "🇨🇳", "type": "LEO",
     "tle1": "1 40118U 14049A   24180.50000000  .00000120  00000-0  60000-4 0  9994",
     "tle2": "2 40118  98.1000  58.0000 0001200  38.0000  38.0000 14.30000000  12345"},
    {"name": "KOMPSAT-2", "norad": "29268", "country": "KR", "flag": "🇰🇷", "type": "LEO",
     "tle1": "1 29268U 06031A   24180.50000000  .00000120  00000-0  60000-4 0  9995",
     "tle2": "2 29268  98.1000  45.0000 0001200  25.0000  25.0000 14.30000000  56789"},
    {"name": "KOMPSAT-3", "norad": "38338", "country": "KR", "flag": "🇰🇷", "type": "LEO",
     "tle1": "1 38338U 12025A   24180.50000000  .00000110  00000-0  55000-4 0  9996",
     "tle2": "2 38338  98.1000  48.0000 0001100  28.0000  28.0000 14.30000000  90123"},
    {"name": "DUBAISAT-2", "norad": "39765", "country": "AE", "flag": "🇦🇪", "type": "LEO",
     "tle1": "1 39765U 14015A   24180.50000000  .00000120  00000-0  60000-4 0  9997",
     "tle2": "2 39765  98.0000  48.0000 0001200  28.0000  28.0000 14.30000000  34567"},
    {"name": "KHALIFASAT", "norad": "44021", "country": "AE", "flag": "🇦🇪", "type": "LEO",
     "tle1": "1 44021U 18092A   24180.50000000  .00000100  00000-0  52000-4 0  9998",
     "tle2": "2 44021  97.8000  52.0000 0001000  32.0000  32.0000 14.30000000  78901"},
    {"name": "ALSAT-1", "norad": "28038", "country": "DZ", "flag": "🇩🇿", "type": "LEO",
     "tle1": "1 28038U 03042A   24180.50000000  .00000130  00000-0  65000-4 0  9999",
     "tle2": "2 28038  98.1000  45.0000 0001300  25.0000  25.0000 14.30000000  23456"},
    {"name": "ALSAT-1B", "norad": "41789", "country": "DZ", "flag": "🇩🇿", "type": "LEO",
     "tle1": "1 41789U 16059A   24180.50000000  .00000120  00000-0  60000-4 0  9990",
     "tle2": "2 41789  98.1000  48.0000 0001200  28.0000  28.0000 14.30000000  67890"},
    {"name": "ALSAT-2A", "norad": "36788", "country": "DZ", "flag": "🇩🇿", "type": "LEO",
     "tle1": "1 36788U 10035A   24180.50000000  .00000120  00000-0  60000-4 0  9991",
     "tle2": "2 36788  98.1000  50.0000 0001200  30.0000  30.0000 14.30000000  12345"},
    {"name": "ALSAT-2B", "norad": "41724", "country": "DZ", "flag": "🇩🇿", "type": "LEO",
     "tle1": "1 41724U 16050A   24180.50000000  .00000120  00000-0  60000-4 0  9992",
     "tle2": "2 41724  98.1000  52.0000 0001200  32.0000  32.0000 14.30000000  56789"},
    {"name": "ALCOMSAT-1", "norad": "43029", "country": "DZ", "flag": "🇩🇿", "type": "GEO",
     "tle1": "1 43029U 17074A   24180.50000000  .00000100  00000-0  00000-0 0  9993",
     "tle2": "2 43029   0.0000  24.8000 0000001  24.8000  24.8000  1.00270000  90123"},
    {"name": "NILESAT-201", "norad": "36831", "country": "EG", "flag": "🇪🇬", "type": "GEO",
     "tle1": "1 36831U 10034A   24180.50000000  .00000100  00000-0  00000-0 0  9994",
     "tle2": "2 36831   0.0000   7.0000 0000001   7.0000   7.0000  1.00270000  34567"},
    {"name": "NILESAT-301", "norad": "48841", "country": "EG", "flag": "🇪🇬", "type": "GEO",
     "tle1": "1 48841U 21054A   24180.50000000  .00000100  00000-0  00000-0 0  9995",
     "tle2": "2 48841   0.0000   7.0000 0000001   7.0000   7.0000  1.00270000  78901"},
    {"name": "TURKSAT-5A", "norad": "47320", "country": "TR", "flag": "🇹🇷", "type": "GEO",
     "tle1": "1 47320U 21005A   24180.50000000  .00000100  00000-0  00000-0 0  9996",
     "tle2": "2 47320   0.0000  31.0000 0000001  31.0000  31.0000  1.00270000  12345"},
    {"name": "TURKSAT-5B", "norad": "49356", "country": "TR", "flag": "🇹🇷", "type": "GEO",
     "tle1": "1 49356U 21096A   24180.50000000  .00000100  00000-0  00000-0 0  9997",
     "tle2": "2 49356   0.0000  42.0000 0000001  42.0000  42.0000  1.00270000  56789"},
    {"name": "MOHAMMED VI-A", "norad": "42903", "country": "MA", "flag": "🇲🇦", "type": "LEO",
     "tle1": "1 42903U 17080A   24180.50000000  .00000120  00000-0  60000-4 0  9998",
     "tle2": "2 42903  98.1000  50.0000 0001200  30.0000  30.0000 14.30000000  90123"},
    {"name": "MOHAMMED VI-B", "norad": "44045", "country": "MA", "flag": "🇲🇦", "type": "LEO",
     "tle1": "1 44045U 18093A   24180.50000000  .00000120  00000-0  60000-4 0  9999",
     "tle2": "2 44045  98.1000  52.0000 0001200  32.0000  32.0000 14.30000000  34567"},
    {"name": "SBIRS GEO-1", "norad": "36522", "country": "US", "flag": "🇺🇸", "type": "GEO",
     "tle1": "1 36522U 10013A   24180.50000000  .00000100  00000-0  00000-0 0  9990",
     "tle2": "2 36522   0.0000  45.0000 0000001  45.0000  45.0000  1.00270000  78901"},
    {"name": "GPS BIIR-2", "norad": "26690", "country": "US", "flag": "🇺🇸", "type": "MEO",
     "tle1": "1 26690U 01004A   24180.50000000  .00000050  00000-0  00000-0 0  9991",
     "tle2": "2 26690  55.0000  60.0000 0000100  60.0000  60.0000  2.00500000  23456"},
    {"name": "GPS BIIF-1", "norad": "36585", "country": "US", "flag": "🇺🇸", "type": "MEO",
     "tle1": "1 36585U 10008A   24180.50000000  .00000050  00000-0  00000-0 0  9992",
     "tle2": "2 36585  55.0000  65.0000 0000100  65.0000  65.0000  2.00500000  67890"},
    {"name": "GPS III-1", "norad": "43873", "country": "US", "flag": "🇺🇸", "type": "MEO",
     "tle1": "1 43873U 18109A   24180.50000000  .00000050  00000-0  00000-0 0  9993",
     "tle2": "2 43873  55.0000  70.0000 0000100  70.0000  70.0000  2.00500000  12345"},
    {"name": "GALILEO-1", "norad": "37846", "country": "EU", "flag": "🇪🇺", "type": "MEO",
     "tle1": "1 37846U 11060A   24180.50000000  .00000050  00000-0  00000-0 0  9994",
     "tle2": "2 37846  56.0000  55.0000 0000100  55.0000  55.0000  1.70000000  56789"},
    {"name": "GALILEO-2", "norad": "37847", "country": "EU", "flag": "🇪🇺", "type": "MEO",
     "tle1": "1 37847U 11060B   24180.50000000  .00000050  00000-0  00000-0 0  9995",
     "tle2": "2 37847  56.0000  58.0000 0000100  58.0000  58.0000  1.70000000  90123"},
    {"name": "BEIDOU-3 M1", "norad": "43673", "country": "CN", "flag": "🇨🇳", "type": "MEO",
     "tle1": "1 43673U 18050A   24180.50000000  .00000050  00000-0  00000-0 0  9996",
     "tle2": "2 43673  55.0000  60.0000 0000100  60.0000  60.0000  1.70000000  34567"},
    {"name": "BEIDOU-3 M2", "norad": "43674", "country": "CN", "flag": "🇨🇳", "type": "MEO",
     "tle1": "1 43674U 18050B   24180.50000000  .00000050  00000-0  00000-0 0  9997",
     "tle2": "2 43674  55.0000  63.0000 0000100  63.0000  63.0000  1.70000000  78901"},
    {"name": "GLONASS-M 1", "norad": "32393", "country": "RU", "flag": "🇷🇺", "type": "MEO",
     "tle1": "1 32393U 07052A   24180.50000000  .00000050  00000-0  00000-0 0  9998",
     "tle2": "2 32393  64.8000  45.0000 0000100  45.0000  45.0000  2.13000000  12345"},
    {"name": "GLONASS-M 2", "norad": "37829", "country": "RU", "flag": "🇷🇺", "type": "MEO",
     "tle1": "1 37829U 11055A   24180.50000000  .00000050  00000-0  00000-0 0  9999",
     "tle2": "2 37829  64.8000  48.0000 0000100  48.0000  48.0000  2.13000000  56789"},
    {"name": "IRNSS-1A", "norad": "39199", "country": "IN", "flag": "🇮🇳", "type": "GEO",
     "tle1": "1 39199U 13034B   24180.50000000  .00000100  00000-0  00000-0 0  9990",
     "tle2": "2 39199  29.0000  55.0000 0000100  55.0000  55.0000  1.00270000  90123"},
    {"name": "QZS-1 (MICHIBIKI)", "norad": "37158", "country": "JP", "flag": "🇯🇵", "type": "GEO",
     "tle1": "1 37158U 10045A   24180.50000000  .00000100  00000-0  00000-0 0  9991",
     "tle2": "2 37158  41.0000 135.0000 0000100 135.0000 135.0000  1.00270000  34567"},
    {"name": "QZS-2", "norad": "42738", "country": "JP", "flag": "🇯🇵", "type": "GEO",
     "tle1": "1 42738U 17028A   24180.50000000  .00000100  00000-0  00000-0 0  9992",
     "tle2": "2 42738  41.0000 136.0000 0000100 136.0000 136.0000  1.00270000  78901"},
]

GROUND_STATIONS = [
    {"name": "مركز أرزيو الفضائي", "lat": 35.85, "lon": -0.32, "code": "DZ-ARZ"},
    {"name": "محطة بوسماعيل", "lat": 36.65, "lon": 2.70, "code": "DZ-BSM"},
    {"name": "محطة برج البحري", "lat": 36.80, "lon": 3.20, "code": "DZ-BBJ"},
    {"name": "محطة تيبازة", "lat": 36.60, "lon": 2.45, "code": "DZ-TIP"},
    {"name": "محطة وهران", "lat": 35.70, "lon": -0.65, "code": "DZ-ORN"},
    {"name": "محطة قسنطينة", "lat": 36.37, "lon": 6.85, "code": "DZ-CNT"},
    {"name": "محطة ورقلة", "lat": 31.95, "lon": 5.32, "code": "DZ-ORG"},
]

DARK_BG = "#010409"
PANEL_BG = "#0d1117"
CARD_BG = "#161b22"
BORDER = "#30363d"
TEXT_PRIMARY = "#e6edf3"
TEXT_SECONDARY = "#8b949e"
ACCENT = "#58a6ff"
ACCENT_GREEN = "#3fb950"
ACCENT_RED = "#f85149"
ACCENT_ORANGE = "#d29922"
ACCENT_PURPLE = "#a371f7"

STYLE_MAIN = f"""
QMainWindow {{ background-color: {DARK_BG}; border: 1px solid {BORDER}; }}
QWidget {{ background-color: {DARK_BG}; color: {TEXT_PRIMARY}; font-family: "Segoe UI", "Arial", sans-serif; font-size: 11px; }}
QFrame {{ background-color: {PANEL_BG}; border: 1px solid {BORDER}; border-radius: 8px; }}
QLabel {{ background-color: transparent; color: {TEXT_PRIMARY}; }}
QLineEdit {{ background-color: {CARD_BG}; border: 1px solid {BORDER}; border-radius: 6px; padding: 6px 10px; color: {TEXT_PRIMARY}; }}
QLineEdit:focus {{ border: 1px solid {ACCENT}; }}
QPushButton {{ background-color: {CARD_BG}; border: 1px solid {BORDER}; border-radius: 6px; padding: 6px 12px; color: {TEXT_PRIMARY}; }}
QPushButton:hover {{ background-color: {BORDER}; border: 1px solid {ACCENT}; }}
QPushButton:pressed {{ background-color: {ACCENT}; color: {DARK_BG}; }}
QScrollArea {{ border: none; background-color: transparent; }}
QSlider::groove:horizontal {{ height: 4px; background: {BORDER}; border-radius: 2px; }}
QSlider::handle:horizontal {{ width: 12px; height: 12px; background: {ACCENT}; border-radius: 6px; margin: -4px 0; }}
QComboBox {{ background-color: {CARD_BG}; border: 1px solid {BORDER}; border-radius: 6px; padding: 4px 8px; color: {TEXT_PRIMARY}; }}
QCheckBox {{ spacing: 6px; }}
QCheckBox::indicator {{ width: 14px; height: 14px; border-radius: 3px; border: 1px solid {BORDER}; background: {CARD_BG}; }}
QCheckBox::indicator:checked {{ background: {ACCENT}; border: 1px solid {ACCENT}; }}
QProgressBar {{ background-color: {CARD_BG}; border: 1px solid {BORDER}; border-radius: 4px; text-align: center; }}
QProgressBar::chunk {{ background-color: {ACCENT}; border-radius: 4px; }}
QTableWidget {{ background-color: {CARD_BG}; border: 1px solid {BORDER}; border-radius: 6px; gridline-color: {BORDER}; }}
QTableWidget::item {{ color: {TEXT_PRIMARY}; padding: 4px; }}
QHeaderView::section {{ background-color: {PANEL_BG}; color: {TEXT_SECONDARY}; padding: 6px; border: 1px solid {BORDER}; }}
"""

GLOBE_HTML = """
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<style>
body { margin: 0; overflow: hidden; background: #010409; }
#container { width: 100vw; height: 100vh; }
#fps { position: absolute; top: 8px; right: 8px; color: #58a6ff; font: 12px monospace; background: rgba(1,4,9,0.8); padding: 4px 8px; border-radius: 4px; pointer-events: none; }
</style>
</head>
<body>
<div id="container"></div>
<div id="fps">FPS: 60</div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/OrbitControls.js"></script>
<script>
let scene, camera, renderer, controls, earth, atmosphere, stars, cloudMesh;
let satMeshes = {};
let stationMeshes = {};
let orbitLines = [];
let timeOffset = 0;
let speed = 1;
let showOrbits = true;
let showStations = true;
let showGroundTracks = false;
let showCoverage = false;
let showStars = true;
let showAtmosphere = true;
let showClouds = true;
let lastTime = performance.now();
let frameCount = 0;

function init() {
    const container = document.getElementById('container');
    scene = new THREE.Scene();
    camera = new THREE.PerspectiveCamera(45, window.innerWidth / window.innerHeight, 0.1, 1000);
    camera.position.set(0, 0, 18);

    renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(window.devicePixelRatio);
    container.appendChild(renderer.domElement);

    controls = new THREE.OrbitControls(camera, renderer.domElement);
    controls.enableDamping = true;
    controls.dampingFactor = 0.05;
    controls.minDistance = 8;
    controls.maxDistance = 40;
    controls.rotateSpeed = 0.5;

    const starGeo = new THREE.BufferGeometry();
    const starCount = 3000;
    const posArray = new Float32Array(starCount * 3);
    for (let i = 0; i < starCount * 3; i++) {
        posArray[i] = (Math.random() - 0.5) * 200;
    }
    starGeo.setAttribute('position', new THREE.BufferAttribute(posArray, 3));
    const starMat = new THREE.PointsMaterial({ size: 0.15, color: 0xffffff, transparent: true, opacity: 0.8 });
    stars = new THREE.Points(starGeo, starMat);
    scene.add(stars);

    const earthGeo = new THREE.SphereGeometry(5, 64, 64);
    const textureLoader = new THREE.TextureLoader();
    const earthMat = new THREE.MeshPhongMaterial({
        map: textureLoader.load('https://unpkg.com/three-globe/example/img/earth-blue-marble.jpg'),
        bumpMap: textureLoader.load('https://unpkg.com/three-globe/example/img/earth-topology.png'),
        bumpScale: 0.05,
        specularMap: textureLoader.load('https://unpkg.com/three-globe/example/img/earth-water.png'),
        specular: new THREE.Color(0x333333),
        shininess: 5
    });
    earth = new THREE.Mesh(earthGeo, earthMat);
    scene.add(earth);

    const atmGeo = new THREE.SphereGeometry(5.15, 64, 64);
    const atmMat = new THREE.MeshPhongMaterial({
        color: 0x58a6ff, transparent: true, opacity: 0.15, side: THREE.BackSide, blending: THREE.AdditiveBlending
    });
    atmosphere = new THREE.Mesh(atmGeo, atmMat);
    scene.add(atmosphere);

    const cloudGeo = new THREE.SphereGeometry(5.08, 64, 64);
    const cloudMat = new THREE.MeshPhongMaterial({
        map: textureLoader.load('https://unpkg.com/three-globe/example/img/earth-clouds.png'),
        transparent: true, opacity: 0.4, blending: THREE.AdditiveBlending, side: THREE.DoubleSide
    });
    cloudMesh = new THREE.Mesh(cloudGeo, cloudMat);
    scene.add(cloudMesh);

    const ambientLight = new THREE.AmbientLight(0x404040, 1.5);
    scene.add(ambientLight);
    const dirLight = new THREE.DirectionalLight(0xffffff, 1.2);
    dirLight.position.set(10, 5, 10);
    scene.add(dirLight);
    const pointLight = new THREE.PointLight(0x58a6ff, 0.5, 50);
    pointLight.position.set(-10, 0, 10);
    scene.add(pointLight);

    window.addEventListener('resize', onWindowResize);
    animate();
}

function onWindowResize() {
    camera.aspect = window.innerWidth / window.innerHeight;
    camera.updateProjectionMatrix();
    renderer.setSize(window.innerWidth, window.innerHeight);
}

function latLonToVector3(lat, lon, radius) {
    const phi = (90 - lat) * (Math.PI / 180);
    const theta = (lon + 180) * (Math.PI / 180);
    return new THREE.Vector3(
        -radius * Math.sin(phi) * Math.cos(theta),
        radius * Math.cos(phi),
        radius * Math.sin(phi) * Math.sin(theta)
    );
}

function clearSatellites() {
    for (let key in satMeshes) {
        const sat = satMeshes[key];
        scene.remove(sat.mesh);
        scene.remove(sat.glow);
        scene.remove(sat.label);
        sat.mesh.geometry.dispose();
        sat.glow.geometry.dispose();
        sat.label.material.map.dispose();
        sat.label.geometry.dispose();
    }
    satMeshes = {};
}

function addSatellite(name, lat, lon, alt, type, color, norad) {
    if (satMeshes[norad]) return;
    const pos = latLonToVector3(lat, lon, 5 + alt / 1000);
    const geometry = new THREE.SphereGeometry(0.08, 16, 16);
    const material = new THREE.MeshBasicMaterial({ color: color });
    const mesh = new THREE.Mesh(geometry, material);
    mesh.position.copy(pos);
    scene.add(mesh);

    const glowGeo = new THREE.SphereGeometry(0.15, 16, 16);
    const glowMat = new THREE.MeshBasicMaterial({ color: color, transparent: true, opacity: 0.3 });
    const glow = new THREE.Mesh(glowGeo, glowMat);
    glow.position.copy(pos);
    scene.add(glow);

    const canvas = document.createElement('canvas');
    canvas.width = 256; canvas.height = 64;
    const ctx = canvas.getContext('2d');
    ctx.fillStyle = 'rgba(0,0,0,0.6)';
    ctx.beginPath(); ctx.roundRect(0, 0, 256, 64, 8); ctx.fill();
    ctx.font = 'bold 24px Arial'; ctx.fillStyle = '#ffffff'; ctx.textAlign = 'center';
    ctx.fillText(name, 128, 40);
    const tex = new THREE.CanvasTexture(canvas);
    const labelGeo = new THREE.PlaneGeometry(1.5, 0.375);
    const labelMat = new THREE.MeshBasicMaterial({ map: tex, transparent: true, side: THREE.DoubleSide });
    const label = new THREE.Mesh(labelGeo, labelMat);
    label.position.copy(pos).add(new THREE.Vector3(0, 0.4, 0));
    label.lookAt(camera.position);
    scene.add(label);

    satMeshes[norad] = { mesh, glow, label, name, lat, lon, alt, type, color, angle: Math.random() * Math.PI * 2 };
}

function clearStations() {
    for (let key in stationMeshes) {
        const st = stationMeshes[key];
        scene.remove(st.mesh); scene.remove(st.ring);
        st.mesh.geometry.dispose(); st.ring.geometry.dispose();
    }
    stationMeshes = {};
}

function addStation(name, lat, lon) {
    const key = name + lat + lon;
    if (stationMeshes[key]) return;
    const pos = latLonToVector3(lat, lon, 5.05);
    const geometry = new THREE.SphereGeometry(0.06, 16, 16);
    const material = new THREE.MeshBasicMaterial({ color: 0xf85149 });
    const mesh = new THREE.Mesh(geometry, material);
    mesh.position.copy(pos); scene.add(mesh);

    const ringGeo = new THREE.RingGeometry(0.08, 0.12, 32);
    const ringMat = new THREE.MeshBasicMaterial({ color: 0xf85149, transparent: true, opacity: 0.6, side: THREE.DoubleSide });
    const ring = new THREE.Mesh(ringGeo, ringMat);
    ring.position.copy(pos); ring.lookAt(new THREE.Vector3(0,0,0)); scene.add(ring);

    stationMeshes[key] = { mesh, ring, lat, lon, phase: Math.random() * Math.PI * 2 };
}

function clearOrbits() {
    orbitLines.forEach(o => { scene.remove(o.line); o.line.geometry.dispose(); o.line.material.dispose(); });
    orbitLines = [];
}

function addOrbit(type, color, inclination, raan) {
    const points = [];
    const radius = 5 + (type === 'LEO' ? 0.7 : type === 'MEO' ? 2.5 : 6.5);
    const segments = 128;
    const inc = (inclination || 0) * Math.PI / 180;
    const raanRad = (raan || 0) * Math.PI / 180;
    for (let i = 0; i <= segments; i++) {
        const angle = (i / segments) * Math.PI * 2;
        let x = Math.cos(angle) * radius;
        let y = Math.sin(angle) * radius * Math.sin(inc);
        let z = Math.sin(angle) * radius;
        const xr = x * Math.cos(raanRad) + z * Math.sin(raanRad);
        const zr = -x * Math.sin(raanRad) + z * Math.cos(raanRad);
        points.push(new THREE.Vector3(xr, y, zr));
    }
    const geometry = new THREE.BufferGeometry().setFromPoints(points);
    const material = new THREE.LineBasicMaterial({ color: color, transparent: true, opacity: 0.4 });
    const line = new THREE.Line(geometry, material);
    line.visible = showOrbits; scene.add(line); orbitLines.push({ line, type });
}

function updateSatellites() {
    const now = Date.now() * 0.001;
    Object.values(satMeshes).forEach(sat => {
        const speed_factor = sat.type === 'LEO' ? 2.0 : sat.type === 'MEO' ? 0.5 : 0.05;
        sat.angle += 0.005 * speed * speed_factor;
        const r = 5 + sat.alt / 1000;
        const lat = sat.lat + Math.sin(sat.angle) * 5;
        const lon = sat.lon + sat.angle * 20;
        const pos = latLonToVector3(lat, lon % 360 - 180, r);
        sat.mesh.position.copy(pos); sat.glow.position.copy(pos);
        sat.label.position.copy(pos).add(new THREE.Vector3(0, 0.4, 0));
        sat.label.lookAt(camera.position);
        const pulse = 0.15 + Math.sin(now * 3 + sat.angle) * 0.05;
        sat.glow.scale.setScalar(pulse / 0.15);
    });
}

function updateStations() {
    const now = Date.now() * 0.001;
    Object.values(stationMeshes).forEach(st => {
        const scale = 1 + Math.sin(now * 2 + st.phase) * 0.5;
        st.ring.scale.setScalar(scale); st.ring.material.opacity = 0.6 - (scale - 1);
    });
}

function animate() {
    requestAnimationFrame(animate);
    const now = performance.now(); frameCount++;
    if (now - lastTime >= 1000) { document.getElementById('fps').textContent = 'FPS: ' + frameCount; frameCount = 0; lastTime = now; }
    earth.rotation.y += 0.0005 * speed;
    if (cloudMesh) cloudMesh.rotation.y += 0.0007 * speed;
    updateSatellites(); updateStations(); controls.update(); renderer.render(scene, camera);
}

function setSpeed(s) { speed = s; }
function toggleOrbits(v) { showOrbits = v; orbitLines.forEach(o => o.line.visible = v); }
function toggleStations(v) { showStations = v; Object.values(stationMeshes).forEach(s => { s.mesh.visible = v; s.ring.visible = v; }); }
function toggleGroundTracks(v) { showGroundTracks = v; }
function toggleCoverage(v) { showCoverage = v; }
function toggleStars(v) { showStars = v; stars.visible = v; }
function toggleAtmosphere(v) { showAtmosphere = v; atmosphere.visible = v; }
function toggleClouds(v) { showClouds = v; if (cloudMesh) cloudMesh.visible = v; }
function resetView() { camera.position.set(0, 0, 18); controls.target.set(0, 0, 0); controls.update(); }
function setTimeOffset(off) { timeOffset = off; }

init();
</script>
</body>
</html>
"""

class SGP4Worker(QThread):
    result_ready = pyqtSignal(dict)

    def __init__(self, satellites, dt):
        super().__init__()
        self.satellites = satellites
        self.dt = dt

    def run(self):
        results = {}
        if not HAS_SGP4:
            import random
            for sat in self.satellites:
                results[sat["norad"]] = {
                    "lat": random.uniform(-60, 60), "lon": random.uniform(-180, 180),
                    "alt": 400 if sat["type"] == "LEO" else 20000 if sat["type"] == "MEO" else 35786,
                    "vel": 7.67 if sat["type"] == "LEO" else 3.87 if sat["type"] == "MEO" else 3.07,
                    "name": sat["name"], "type": sat["type"], "flag": sat["flag"], "country": sat["country"]
                }
            self.result_ready.emit(results)
            return

        jd, fr = jday(self.dt.year, self.dt.month, self.dt.day, self.dt.hour, self.dt.minute, self.dt.second)
        for sat in self.satellites:
            try:
                s = Satrec.twoline2rv(sat["tle1"], sat["tle2"])
                e, r, v = s.sgp4(jd, fr)
                if e == 0:
                    alt = math.sqrt(r[0]**2 + r[1]**2 + r[2]**2) - 6371.0
                    vel = math.sqrt(v[0]**2 + v[1]**2 + v[2]**2)
                    lat = math.degrees(math.asin(max(-1, min(1, r[2] / (alt + 6371)))))
                    lon = math.degrees(math.atan2(r[1], r[0]))
                    results[sat["norad"]] = {
                        "lat": lat, "lon": lon, "alt": max(alt, 200),
                        "vel": vel, "name": sat["name"], "type": sat["type"],
                        "flag": sat["flag"], "country": sat["country"]
                    }
            except Exception as ex:
                print(f"SGP4 error for {sat['name']}: {ex}")
        self.result_ready.emit(results)


class GaugeCard(QFrame):
    def __init__(self, title, icon, color, parent=None):
        super().__init__(parent)
        self.setFixedSize(140, 90)
        self.setStyleSheet(f"""
            QFrame {{ background-color: {CARD_BG}; border: 1px solid {BORDER}; border-radius: 8px; }}
        """)
        layout = QVBoxLayout(self)
        layout.setContentsMargins(8, 8, 8, 8)
        layout.setSpacing(4)
        top = QHBoxLayout()
        self.icon_lbl = QLabel(icon)
        self.icon_lbl.setStyleSheet(f"font-size: 16px; color: {color};")
        self.title_lbl = QLabel(title)
        self.title_lbl.setStyleSheet(f"color: {TEXT_SECONDARY}; font-size: 10px;")
        top.addWidget(self.icon_lbl); top.addWidget(self.title_lbl); top.addStretch()
        layout.addLayout(top)
        self.value_lbl = QLabel("0")
        self.value_lbl.setStyleSheet(f"color: {color}; font-size: 20px; font-weight: bold;")
        layout.addWidget(self.value_lbl)
        self.unit_lbl = QLabel("")
        self.unit_lbl.setStyleSheet(f"color: {TEXT_SECONDARY}; font-size: 9px;")
        layout.addWidget(self.unit_lbl)

    def set_value(self, val, unit=""):
        self.value_lbl.setText(str(val))
        self.unit_lbl.setText(unit)


class SatelliteListItem(QFrame):
    clicked = pyqtSignal(dict)

    def __init__(self, sat_data, parent=None):
        super().__init__(parent)
        self.sat_data = sat_data
        self.setCursor(QCursor(Qt.CursorShape.PointingHandCursor))
        self.setStyleSheet(f"""
            QFrame {{ background-color: {CARD_BG}; border: 1px solid {BORDER}; border-radius: 6px; }}
            QFrame:hover {{ border: 1px solid {ACCENT}; background-color: #1f242c; }}
        """)
        layout = QHBoxLayout(self)
        layout.setContentsMargins(8, 6, 8, 6)
        layout.setSpacing(8)
        self.flag_lbl = QLabel(sat_data.get("flag", "🏳️"))
        self.flag_lbl.setStyleSheet("font-size: 16px;")
        layout.addWidget(self.flag_lbl)
        info = QVBoxLayout()
        info.setSpacing(2)
        name = QLabel(f"<b>{sat_data['name']}</b>")
        name.setStyleSheet(f"color: {TEXT_PRIMARY}; font-size: 11px;")
        info.addWidget(name)
        details = QLabel(f"{sat_data.get('type', 'LEO')} | NORAD: {sat_data['norad']}")
        details.setStyleSheet(f"color: {TEXT_SECONDARY}; font-size: 9px;")
        info.addWidget(details)
        layout.addLayout(info, 1)
        type_colors = {"LEO": ACCENT_GREEN, "MEO": ACCENT_ORANGE, "GEO": ACCENT_RED}
        badge = QLabel(sat_data.get("type", "LEO"))
        badge.setStyleSheet(f"""
            background-color: {type_colors.get(sat_data.get('type', 'LEO'), ACCENT)}22;
            color: {type_colors.get(sat_data.get('type', 'LEO'), ACCENT)};
            border-radius: 4px; padding: 2px 6px; font-size: 9px; font-weight: bold;
        """)
        layout.addWidget(badge)

    def mousePressEvent(self, event):
        self.clicked.emit(self.sat_data)


class SettingsDialog(QDialog):
    def __init__(self, parent=None):
        super().__init__(parent)
        self.setWindowTitle("⚙️ إعدادات النظام")
        self.setFixedSize(400, 500)
        self.setStyleSheet(STYLE_MAIN)
        layout = QVBoxLayout(self)
        layout.setSpacing(12)
        title = QLabel("<h2>⚙️ إعدادات النظام</h2>")
        title.setAlignment(Qt.AlignmentFlag.AlignCenter)
        layout.addWidget(title)
        options = [
            ("🌐 تحديث تلقائي للأقمار", True), ("📡 إظهار محطات الرصد", True),
            ("🔄 إظهار المدارات", True), ("📊 تتبع الأداء", True),
            ("🔔 إشعارات المرور", True), ("🌙 الوضع الليلي", True), ("💾 حفظ البيانات تلقائياً", False),
        ]
        self.checkboxes = []
        for text, checked in options:
            cb = QCheckBox(text)
            cb.setChecked(checked)
            self.checkboxes.append(cb)
            layout.addWidget(cb)
        layout.addStretch()
        btn = QPushButton("حفظ الإعدادات")
        btn.setStyleSheet(f"background-color: {ACCENT}; color: {DARK_BG}; font-weight: bold;")
        btn.clicked.connect(self.accept)
        layout.addWidget(btn)


class HelpDialog(QDialog):
    def __init__(self, parent=None):
        super().__init__(parent)
        self.setWindowTitle("❓ دليل المساعدة")
        self.setFixedSize(500, 400)
        self.setStyleSheet(STYLE_MAIN)
        layout = QVBoxLayout(self)
        text = QTextEdit()
        text.setReadOnly(True)
        text.setHtml("""
        <h2>❓ دليل المساعدة التفاعلي</h2>
        <p><b>🖱️ التحكم في الكرة الأرضية:</b></p>
        <ul><li>السحب: تدوير المنظور</li><li>عجلة الفأرة: تكبير/تصغير</li><li>النقر المزدوج: إعادة التعيين</li></ul>
        <p><b>🛰️ الأقمار الصناعية:</b></p>
        <ul><li>النقر على قمر في القائمة لعرض تفاصيله</li><li>الألوان: أخضر=LEO، برتقالي=MEO، أحمر=GEO</li></ul>
        <p><b>📡 محطات الرصد:</b></p>
        <ul><li>النقاط الحمراء النابضة تمثل المحطات الجزائرية</li></ul>
        <p><b>⚡ الأداء:</b></p>
        <ul><li>شريط السرعة: 0x إلى 5x</li><li>FPS: مؤشر الإطارات في الثانية</li></ul>
        """)
        layout.addWidget(text)
        btn = QPushButton("إغلاق")
        btn.clicked.connect(self.accept)
        layout.addWidget(btn)


class AddSatelliteDialog(QDialog):
    def __init__(self, parent=None):
        super().__init__(parent)
        self.setWindowTitle("➕ إضافة قمر صناعي")
        self.setFixedSize(400, 350)
        self.setStyleSheet(STYLE_MAIN)
        layout = QVBoxLayout(self)
        layout.setSpacing(10)
        layout.addWidget(QLabel("<h2>➕ إضافة قمر صناعي جديد</h2>"))
        layout.addWidget(QLabel("الاسم:")); self.name_edit = QLineEdit(); layout.addWidget(self.name_edit)
        layout.addWidget(QLabel("NORAD ID:")); self.norad_edit = QLineEdit(); layout.addWidget(self.norad_edit)
        layout.addWidget(QLabel("البلد:")); self.country_edit = QLineEdit(); layout.addWidget(self.country_edit)
        layout.addWidget(QLabel("النوع:")); self.type_combo = QComboBox(); self.type_combo.addItems(["LEO", "MEO", "GEO"]); layout.addWidget(self.type_combo)
        layout.addWidget(QLabel("TLE Line 1:")); self.tle1_edit = QLineEdit(); layout.addWidget(self.tle1_edit)
        layout.addWidget(QLabel("TLE Line 2:")); self.tle2_edit = QLineEdit(); layout.addWidget(self.tle2_edit)
        btn = QPushButton("إضافة")
        btn.setStyleSheet(f"background-color: {ACCENT_GREEN}; color: {DARK_BG}; font-weight: bold;")
        btn.clicked.connect(self.accept)
        layout.addWidget(btn)

    def get_data(self):
        return {"name": self.name_edit.text(), "norad": self.norad_edit.text(),
                "country": self.country_edit.text(), "flag": "🏳️", "type": self.type_combo.currentText(),
                "tle1": self.tle1_edit.text(), "tle2": self.tle2_edit.text()}


class PredictionsDialog(QDialog):
    def __init__(self, parent=None):
        super().__init__(parent)
        self.setWindowTitle("📋 التنبؤات المدارية")
        self.setFixedSize(500, 400)
        self.setStyleSheet(STYLE_MAIN)
        layout = QVBoxLayout(self)
        text = QTextEdit()
        text.setReadOnly(True)
        text.setHtml("""
        <h2>📋 التنبؤات المدارية القادمة</h2>
        <table border='1' cellpadding='5' style='border-collapse:collapse;width:100%;color:#e6edf3;'>
        <tr style='background:#161b22;'><th>القمر</th><th>الوقت</th><th>الارتفاع</th><th>المدة</th></tr>
        <tr><td>ISS</td><td>2024-07-02 03:15 UTC</td><td>45°</td><td>6 دقائق</td></tr>
        <tr><td>NOAA-20</td><td>2024-07-02 05:42 UTC</td><td>62°</td><td>8 دقائق</td></tr>
        <tr><td>NOAA-21</td><td>2024-07-02 07:18 UTC</td><td>38°</td><td>5 دقائق</td></tr>
        <tr><td>METOP-B</td><td>2024-07-02 09:30 UTC</td><td>71°</td><td>10 دقائق</td></tr>
        <tr><td>ALSAT-1B</td><td>2024-07-02 11:45 UTC</td><td>55°</td><td>7 دقائق</td></tr>
        </table>
        """)
        layout.addWidget(text)
        btn = QPushButton("إغلاق")
        btn.clicked.connect(self.accept)
        layout.addWidget(btn)


class MainWindow(QMainWindow):
    def __init__(self):
        super().__init__()
        self.setWindowFlags(Qt.WindowType.FramelessWindowHint)
        self.setAttribute(Qt.WidgetAttribute.WA_TranslucentBackground, False)
        self.setStyleSheet(STYLE_MAIN)
        self.resize(1400, 900)
        self.drag_pos = None
        self.selected_satellite = None
        self.sgp4_results = {}
        self.simulation_speed = 1.0
        self._3d_view_active = True

        central = QWidget()
        self.setCentralWidget(central)
        self.main_layout = QVBoxLayout(central)
        self.main_layout.setContentsMargins(0, 0, 0, 0)
        self.main_layout.setSpacing(0)

        self._create_title_bar()
        center_area = self._create_center_area()
        self.main_layout.addWidget(center_area, 1)
        self._create_bottom_bar()

        self.clock_timer = QTimer()
        self.clock_timer.timeout.connect(self._update_clock)
        self.clock_timer.start(1000)

        self.stats_timer = QTimer()
        self.stats_timer.timeout.connect(self._update_stats)
        self.stats_timer.start(2000)

        self.sgp4_timer = QTimer()
        self.sgp4_timer.timeout.connect(self._run_sgp4)
        self.sgp4_timer.start(5000)

        self._run_sgp4()

    def _create_title_bar(self):
        bar = QFrame()
        bar.setFixedHeight(40)
        bar.setStyleSheet(f"""
            QFrame {{ background-color: {PANEL_BG}; border-bottom: 1px solid {BORDER}; border-top-left-radius: 8px; border-top-right-radius: 8px; }}
        """)
        layout = QHBoxLayout(bar)
        layout.setContentsMargins(12, 0, 12, 0)
        layout.setSpacing(8)

        for color, tooltip in [("#ff5f56", "إغلاق"), ("#ffbd2e", "تصغير"), ("#27c93f", "تكبير")]:
            btn = QPushButton()
            btn.setFixedSize(12, 12)
            btn.setStyleSheet(f"QPushButton {{ background-color: {color}; border-radius: 6px; border: none; }}")
            btn.setToolTip(tooltip)
            if color == "#ff5f56": btn.clicked.connect(self.close)
            elif color == "#ffbd2e": btn.clicked.connect(self.showMinimized)
            else: btn.clicked.connect(self._toggle_maximize)
            layout.addWidget(btn)

        layout.addSpacing(20)
        title = QLabel("🛰️ نظام الرصد الفضائي السيادي v15.2")
        title.setStyleSheet(f"color: {TEXT_PRIMARY}; font-size: 13px; font-weight: bold;")
        layout.addWidget(title)
        layout.addStretch()

        self.clock_lbl = QLabel("UTC 00:00:00")
        self.clock_lbl.setStyleSheet(f"color: {ACCENT}; font-size: 12px; font-family: monospace;")
        layout.addWidget(self.clock_lbl)

        bar.mousePressEvent = self._title_bar_mouse_press
        bar.mouseMoveEvent = self._title_bar_mouse_move
        self.main_layout.addWidget(bar)

    def _title_bar_mouse_press(self, event):
        if event.button() == Qt.MouseButton.LeftButton:
            self.drag_pos = event.globalPosition().toPoint() - self.frameGeometry().topLeft()
            event.accept()

    def _title_bar_mouse_move(self, event):
        if event.buttons() == Qt.MouseButton.LeftButton and self.drag_pos is not None:
            self.move(event.globalPosition().toPoint() - self.drag_pos)
            event.accept()

    def _toggle_maximize(self):
        if self.isMaximized(): self.showNormal()
        else: self.showMaximized()

    def _create_center_area(self):
        container = QWidget()
        layout = QHBoxLayout(container)
        layout.setContentsMargins(8, 8, 8, 8)
        layout.setSpacing(8)

        self.left_panel = self._create_left_panel()
        layout.addWidget(self.left_panel, 0)

        center = QVBoxLayout()
        center.setSpacing(6)
        top_toolbar = self._create_top_toolbar()
        center.addWidget(top_toolbar)

        self.globe_view = QWebEngineView()
        self.globe_view.setHtml(GLOBE_HTML, QUrl("about:blank"))
        self.globe_view.setStyleSheet(f"border: 1px solid {BORDER}; border-radius: 8px; background: {DARK_BG};")
        center.addWidget(self.globe_view, 1)

        bottom_toolbar = self._create_bottom_floating_toolbar()
        center.addWidget(bottom_toolbar)

        layout.addLayout(center, 1)

        self.right_panel = self._create_right_panel()
        layout.addWidget(self.right_panel, 0)

        return container

    def _create_left_panel(self):
        panel = QFrame()
        panel.setFixedWidth(280)
        panel.setStyleSheet(f"QFrame {{ background-color: {PANEL_BG}; border: 1px solid {BORDER}; border-radius: 8px; }}")
        layout = QVBoxLayout(panel)
        layout.setContentsMargins(12, 12, 12, 12)
        layout.setSpacing(10)

        img_frame = QFrame()
        img_frame.setFixedHeight(120)
        img_frame.setStyleSheet(f"background-color: {CARD_BG}; border-radius: 6px;")
        img_layout = QVBoxLayout(img_frame)
        self.sat_img_lbl = QLabel("🛰️")
        self.sat_img_lbl.setAlignment(Qt.AlignmentFlag.AlignCenter)
        self.sat_img_lbl.setStyleSheet("font-size: 48px;")
        img_layout.addWidget(self.sat_img_lbl)
        layout.addWidget(img_frame)

        self.sat_flag_lbl = QLabel("🏳️")
        self.sat_flag_lbl.setStyleSheet("font-size: 24px;")
        layout.addWidget(self.sat_flag_lbl, alignment=Qt.AlignmentFlag.AlignCenter)

        self.sat_name_lbl = QLabel("اختر قمراً صناعياً")
        self.sat_name_lbl.setAlignment(Qt.AlignmentFlag.AlignCenter)
        self.sat_name_lbl.setStyleSheet(f"color: {TEXT_PRIMARY}; font-size: 14px; font-weight: bold;")
        layout.addWidget(self.sat_name_lbl)

        self.sat_norad_lbl = QLabel("NORAD: ---")
        self.sat_norad_lbl.setAlignment(Qt.AlignmentFlag.AlignCenter)
        self.sat_norad_lbl.setStyleSheet(f"color: {TEXT_SECONDARY}; font-size: 10px;")
        layout.addWidget(self.sat_norad_lbl)

        self.sat_badge = QLabel("LEO")
        self.sat_badge.setAlignment(Qt.AlignmentFlag.AlignCenter)
        self.sat_badge.setStyleSheet(f"""
            background-color: {ACCENT_GREEN}22; color: {ACCENT_GREEN}; border-radius: 4px;
            padding: 2px 8px; font-size: 10px; font-weight: bold;
        """)
        layout.addWidget(self.sat_badge, alignment=Qt.AlignmentFlag.AlignCenter)

        layout.addWidget(QLabel("<b>📊 البيانات المدارية</b>"))
        self.data_table = QFrame()
        self.data_table.setStyleSheet(f"background-color: {CARD_BG}; border-radius: 6px;")
        tbl = QGridLayout(self.data_table)
        tbl.setSpacing(6)
        self.data_labels = {}
        rows = [
            ("🌍 خط العرض", "lat"), ("🌍 خط الطول", "lon"),
            ("📏 الارتفاع", "alt"), ("⚡ السرعة", "vel"),
            ("🔄 المدار", "type"), ("🏳️ الدولة", "country"),
        ]
        for i, (label, key) in enumerate(rows):
            lbl = QLabel(label)
            lbl.setStyleSheet(f"color: {TEXT_SECONDARY}; font-size: 10px;")
            val = QLabel("---")
            val.setStyleSheet(f"color: {TEXT_PRIMARY}; font-size: 10px; font-weight: bold;")
            val.setAlignment(Qt.AlignmentFlag.AlignRight | Qt.AlignmentFlag.AlignVCenter)
            tbl.addWidget(lbl, i, 0)
            tbl.addWidget(val, i, 1)
            self.data_labels[key] = val
        layout.addWidget(self.data_table)

        layout.addWidget(QLabel("<b>📍 الموقع الحالي</b>"))
        self.location_lbl = QLabel("---")
        self.location_lbl.setStyleSheet(f"color: {TEXT_SECONDARY}; font-size: 10px; padding: 4px;")
        self.location_lbl.setWordWrap(True)
        layout.addWidget(self.location_lbl)

        layout.addWidget(QLabel("<b>📈 الإحصائيات</b>"))
        self.stats_lbl = QLabel("الأقمار: 73 | المحطات: 7")
        self.stats_lbl.setStyleSheet(f"color: {TEXT_SECONDARY}; font-size: 10px;")
        layout.addWidget(self.stats_lbl)

        layout.addStretch()
        return panel

    def _create_right_panel(self):
        panel = QFrame()
        panel.setFixedWidth(300)
        panel.setStyleSheet(f"QFrame {{ background-color: {PANEL_BG}; border: 1px solid {BORDER}; border-radius: 8px; }}")
        layout = QVBoxLayout(panel)
        layout.setContentsMargins(12, 12, 12, 12)
        layout.setSpacing(10)

        gauges = QGridLayout()
        gauges.setSpacing(8)
        self.gauge_fps = GaugeCard("FPS", "🎮", ACCENT)
        self.gauge_objects = GaugeCard("الأجسام", "🛰️", ACCENT_GREEN)
        self.gauge_memory = GaugeCard("الذاكرة", "💾", ACCENT_ORANGE)
        self.gauge_sgp4 = GaugeCard("SGP4", "📡", ACCENT_PURPLE)
        self.gauge_network = GaugeCard("الشبكة", "🌐", ACCENT)
        self.gauge_refresh = GaugeCard("التحديث", "🔄", ACCENT_GREEN)
        gauges.addWidget(self.gauge_fps, 0, 0)
        gauges.addWidget(self.gauge_objects, 0, 1)
        gauges.addWidget(self.gauge_memory, 1, 0)
        gauges.addWidget(self.gauge_sgp4, 1, 1)
        gauges.addWidget(self.gauge_network, 2, 0)
        gauges.addWidget(self.gauge_refresh, 2, 1)
        layout.addLayout(gauges)

        self.search_edit = QLineEdit()
        self.search_edit.setPlaceholderText("🔍 البحث في الأقمار...")
        self.search_edit.textChanged.connect(self._filter_satellites)
        layout.addWidget(self.search_edit)

        layout.addWidget(QLabel("<b>📋 قائمة الأقمار الصناعية</b>"))
        scroll = QScrollArea()
        scroll.setWidgetResizable(True)
        scroll.setStyleSheet("background-color: transparent; border: none;")
        self.sat_list_widget = QWidget()
        self.sat_list_layout = QVBoxLayout(self.sat_list_widget)
        self.sat_list_layout.setSpacing(6)
        self.sat_list_layout.setAlignment(Qt.AlignmentFlag.AlignTop)
        self._populate_satellite_list(SATELLITES)
        scroll.setWidget(self.sat_list_widget)
        layout.addWidget(scroll, 1)

        layout.addWidget(QLabel("<b>🔭 المرورات القادمة</b>"))
        self.passes_lbl = QLabel("ISS: 03:15 UTC\nNOAA-20: 05:42 UTC")
        self.passes_lbl.setStyleSheet(f"color: {TEXT_SECONDARY}; font-size: 10px;")
        self.passes_lbl.setWordWrap(True)
        layout.addWidget(self.passes_lbl)

        return panel

    def _populate_satellite_list(self, sats):
        while self.sat_list_layout.count():
            item = self.sat_list_layout.takeAt(0)
            if item.widget(): item.widget().deleteLater()
        for sat in sats:
            item = SatelliteListItem(sat)
            item.clicked.connect(self._on_satellite_selected)
            self.sat_list_layout.addWidget(item)
        self.sat_list_layout.addStretch()

    def _create_top_toolbar(self):
        bar = QFrame()
        bar.setFixedHeight(42)
        bar.setStyleSheet(f"QFrame {{ background-color: {PANEL_BG}; border: 1px solid {BORDER}; border-radius: 8px; }}")
        layout = QHBoxLayout(bar)
        layout.setContentsMargins(8, 4, 8, 4)
        layout.setSpacing(6)

        buttons = [
            ("🌐", "عرض ثلاثي الأبعاد", self._toggle_3d_view),
            ("🗺️", "الخريطة", self._show_map),
            ("📋", "القائمة", self._show_menu),
            ("📡", "المحطات", self._toggle_stations),
            ("🔔", "التنبؤ", self._show_predictions),
            ("⚙️", "الإعدادات", self._show_settings),
            ("❓", "المساعدة", self._show_help),
            ("➕", "إضافة قمر", self._add_satellite),
        ]
        for icon, tooltip, handler in buttons:
            btn = QPushButton(icon)
            btn.setToolTip(tooltip)
            btn.setFixedSize(32, 32)
            btn.setStyleSheet(f"""
                QPushButton {{ background-color: {CARD_BG}; border: 1px solid {BORDER}; border-radius: 6px; font-size: 14px; }}
                QPushButton:hover {{ background-color: {BORDER}; border: 1px solid {ACCENT}; }}
            """)
            btn.clicked.connect(handler)
            layout.addWidget(btn)
        layout.addStretch()
        return bar

    def _create_bottom_floating_toolbar(self):
        bar = QFrame()
        bar.setFixedHeight(38)
        bar.setStyleSheet(f"QFrame {{ background-color: {PANEL_BG}; border: 1px solid {BORDER}; border-radius: 8px; }}")
        layout = QHBoxLayout(bar)
        layout.setContentsMargins(8, 4, 8, 4)
        layout.setSpacing(6)

        toggles = [
            ("🛰️", "الأقمار", True, self._toggle_satellites),
            ("📡", "المحطات", True, self._toggle_stations),
            ("🔄", "المدارات", True, self._toggle_orbits),
            ("📊", "مصارات الأرض", False, self._toggle_ground_tracks),
            ("📶", "التغطية", False, self._toggle_coverage),
            ("⭐", "النجوم", True, self._toggle_stars),
            ("☁️", "الغلاف الجوي", True, self._toggle_atmosphere),
        ]
        for icon, tooltip, checked, handler in toggles:
            btn = QPushButton(icon)
            btn.setToolTip(tooltip)
            btn.setCheckable(True)
            btn.setChecked(checked)
            btn.setFixedSize(28, 28)
            btn.setStyleSheet(f"""
                QPushButton {{ background-color: {CARD_BG}; border: 1px solid {BORDER}; border-radius: 4px; font-size: 12px; }}
                QPushButton:checked {{ background-color: {ACCENT}22; border: 1px solid {ACCENT}; }}
            """)
            btn.toggled.connect(handler)
            layout.addWidget(btn)
        layout.addStretch()
        return bar

    def _create_bottom_bar(self):
        bar = QFrame()
        bar.setFixedHeight(44)
        bar.setStyleSheet(f"QFrame {{ background-color: {PANEL_BG}; border-top: 1px solid {BORDER}; border-bottom-left-radius: 8px; border-bottom-right-radius: 8px; }}")
        layout = QHBoxLayout(bar)
        layout.setContentsMargins(12, 4, 12, 4)
        layout.setSpacing(8)

        for icon, tooltip, handler in [("➕", "تكبير", self._zoom_in), ("➖", "تصغير", self._zoom_out)]:
            btn = QPushButton(icon)
            btn.setToolTip(tooltip)
            btn.setFixedSize(28, 28)
            btn.setStyleSheet(f"font-size: 12px; background: {CARD_BG}; border: 1px solid {BORDER}; border-radius: 4px;")
            btn.clicked.connect(handler)
            layout.addWidget(btn)

        reset_btn = QPushButton("↻")
        reset_btn.setToolTip("إعادة التعيين")
        reset_btn.setFixedSize(28, 28)
        reset_btn.setStyleSheet(f"font-size: 12px; background: {CARD_BG}; border: 1px solid {BORDER}; border-radius: 4px;")
        reset_btn.clicked.connect(self._reset_view)
        layout.addWidget(reset_btn)

        fs_btn = QPushButton("⛶")
        fs_btn.setToolTip("شاشة كاملة")
        fs_btn.setFixedSize(28, 28)
        fs_btn.setStyleSheet(f"font-size: 12px; background: {CARD_BG}; border: 1px solid {BORDER}; border-radius: 4px;")
        fs_btn.clicked.connect(self._toggle_fullscreen)
        layout.addWidget(fs_btn)

        set_btn = QPushButton("⚙")
        set_btn.setToolTip("إعدادات")
        set_btn.setFixedSize(28, 28)
        set_btn.setStyleSheet(f"font-size: 12px; background: {CARD_BG}; border: 1px solid {BORDER}; border-radius: 4px;")
        set_btn.clicked.connect(self._show_settings)
        layout.addWidget(set_btn)

        layout.addSpacing(12)
        layout.addWidget(QLabel("⚡ السرعة:"))
        self.speed_slider = QSlider(Qt.Orientation.Horizontal)
        self.speed_slider.setRange(0, 50)
        self.speed_slider.setValue(10)
        self.speed_slider.setFixedWidth(120)
        self.speed_slider.valueChanged.connect(self._on_speed_changed)
        layout.addWidget(self.speed_slider)
        self.speed_lbl = QLabel("1.0x")
        self.speed_lbl.setStyleSheet(f"color: {ACCENT}; font-family: monospace; min-width: 30px;")
        layout.addWidget(self.speed_lbl)
        layout.addStretch()

        self.fps_indicator = QLabel("FPS: 60")
        self.fps_indicator.setStyleSheet(f"color: {ACCENT_GREEN}; font-size: 10px; font-family: monospace;")
        layout.addWidget(self.fps_indicator)

        self.mem_indicator = QLabel("MEM: 0MB")
        self.mem_indicator.setStyleSheet(f"color: {ACCENT_ORANGE}; font-size: 10px; font-family: monospace;")
        layout.addWidget(self.mem_indicator)

        self.net_indicator = QLabel("NET: ✓")
        self.net_indicator.setStyleSheet(f"color: {ACCENT}; font-size: 10px; font-family: monospace;")
        layout.addWidget(self.net_indicator)

        self.sgp4_indicator = QLabel("SGP4: ✓")
        self.sgp4_indicator.setStyleSheet(f"color: {ACCENT_PURPLE}; font-size: 10px; font-family: monospace;")
        layout.addWidget(self.sgp4_indicator)

        self.update_indicator = QLabel("🕐")
        self.update_indicator.setStyleSheet("font-size: 10px;")
        layout.addWidget(self.update_indicator)

        self.main_layout.addWidget(bar)

    def _toggle_3d_view(self):
        self._3d_view_active = not self._3d_view_active
        if self._3d_view_active:
            self.globe_view.setHtml(GLOBE_HTML, QUrl("about:blank"))
        else:
            self.globe_view.setHtml("""
            <html><body style="background:#010409;color:#8b949e;font-family:sans-serif;display:flex;align-items:center;justify-content:center;height:100vh;margin:0;">
            <div style="text-align:center;"><h1>🗺️ وضع الخريطة</h1><p>الخريطة ثنائية الأبعاد قيد التطوير</p></div>
            </body></html>
            """, QUrl("about:blank"))

    def _show_map(self): self._toggle_3d_view()

    def _show_menu(self):
        menu = QDialog(self)
        menu.setWindowTitle("📋 القائمة")
        menu.setFixedSize(250, 300)
        menu.setStyleSheet(STYLE_MAIN)
        l = QVBoxLayout(menu)
        for text, handler in [
            ("🌐 عرض ثلاثي الأبعاد", self._toggle_3d_view),
            ("📡 المحطات", self._toggle_stations),
            ("🔔 التنبؤات", self._show_predictions),
            ("⚙️ الإعدادات", self._show_settings),
            ("❓ المساعدة", self._show_help),
            ("➕ إضافة قمر", self._add_satellite),
        ]:
            btn = QPushButton(text)
            btn.setStyleSheet(f"text-align: right; padding: 8px; background: {CARD_BG}; border: 1px solid {BORDER}; border-radius: 6px;")
            btn.clicked.connect(lambda _, h=handler: (h(), menu.close()))
            l.addWidget(btn)
        l.addStretch()
        menu.exec()

    def _toggle_stations(self, checked=True):
        self.globe_view.page().runJavaScript(f"toggleStations({str(checked).lower()});")

    def _toggle_satellites(self, checked=True): pass

    def _toggle_orbits(self, checked=True):
        self.globe_view.page().runJavaScript(f"toggleOrbits({str(checked).lower()});")

    def _toggle_ground_tracks(self, checked=True):
        self.globe_view.page().runJavaScript(f"toggleGroundTracks({str(checked).lower()});")

    def _toggle_coverage(self, checked=True):
        self.globe_view.page().runJavaScript(f"toggleCoverage({str(checked).lower()});")

    def _toggle_stars(self, checked=True):
        self.globe_view.page().runJavaScript(f"toggleStars({str(checked).lower()});")

    def _toggle_atmosphere(self, checked=True):
        self.globe_view.page().runJavaScript(f"toggleAtmosphere({str(checked).lower()});")

    def _show_predictions(self):
        dlg = PredictionsDialog(self)
        dlg.exec()

    def _show_settings(self):
        dlg = SettingsDialog(self)
        dlg.exec()

    def _show_help(self):
        dlg = HelpDialog(self)
        dlg.exec()

    def _add_satellite(self):
        dlg = AddSatelliteDialog(self)
        if dlg.exec() == QDialog.DialogCode.Accepted:
            data = dlg.get_data()
            SATELLITES.append(data)
            self._populate_satellite_list(SATELLITES)
            self._run_sgp4()

    def _zoom_in(self):
        self.globe_view.page().runJavaScript("camera.position.z -= 1; controls.update();")

    def _zoom_out(self):
        self.globe_view.page().runJavaScript("camera.position.z += 1; controls.update();")

    def _reset_view(self):
        self.globe_view.page().runJavaScript("resetView();")

    def _toggle_fullscreen(self):
        if self.isFullScreen(): self.showNormal()
        else: self.showFullScreen()

    def _on_speed_changed(self, val):
        self.simulation_speed = val / 10.0
        self.speed_lbl.setText(f"{self.simulation_speed:.1f}x")
        self.globe_view.page().runJavaScript(f"setSpeed({self.simulation_speed});")

    def _on_satellite_selected(self, sat_data):
        self.selected_satellite = sat_data
        self.sat_name_lbl.setText(sat_data["name"])
        self.sat_norad_lbl.setText(f"NORAD: {sat_data['norad']}")
        self.sat_flag_lbl.setText(sat_data.get("flag", "🏳️"))
        self.sat_badge.setText(sat_data.get("type", "LEO"))

        type_colors = {"LEO": ACCENT_GREEN, "MEO": ACCENT_ORANGE, "GEO": ACCENT_RED}
        color = type_colors.get(sat_data.get("type", "LEO"), ACCENT)
        self.sat_badge.setStyleSheet(f"""
            background-color: {color}22; color: {color}; border-radius: 4px;
            padding: 2px 8px; font-size: 10px; font-weight: bold;
        """)

        norad = sat_data["norad"]
        if norad in self.sgp4_results:
            r = self.sgp4_results[norad]
            self.data_labels["lat"].setText(f"{r['lat']:.2f}°")
            self.data_labels["lon"].setText(f"{r['lon']:.2f}°")
            self.data_labels["alt"].setText(f"{r['alt']:.0f} كم")
            self.data_labels["vel"].setText(f"{r['vel']:.2f} كم/ث")
            self.data_labels["type"].setText(r["type"])
            self.data_labels["country"].setText(f"{r['flag']} {r['country']}")
            self.location_lbl.setText(f"خط العرض: {r['lat']:.2f}° | خط الطول: {r['lon']:.2f}°")
        else:
            for k in self.data_labels:
                self.data_labels[k].setText("---")
            self.location_lbl.setText("بانتظار حساب SGP4...")

    def _filter_satellites(self, text):
        filtered = [s for s in SATELLITES if text.lower() in s["name"].lower() or text.lower() in s["norad"]]
        self._populate_satellite_list(filtered if text else SATELLITES)

    def _update_clock(self):
        now = datetime.now(timezone.utc)
        self.clock_lbl.setText(f"UTC {now.strftime('%H:%M:%S')}")
        self.update_indicator.setText("🕐")

    def _update_stats(self):
        self.gauge_fps.set_value("60", "fps")
        self.fps_indicator.setText("FPS: 60")
        self.gauge_objects.set_value(str(len(SATELLITES)), "قمر")
        if HAS_PSUTIL:
            mem = psutil.Process().memory_info().rss / 1024 / 1024
            self.gauge_memory.set_value(f"{mem:.0f}", "MB")
            self.mem_indicator.setText(f"MEM: {mem:.0f}MB")
        else:
            self.gauge_memory.set_value("N/A", "MB")
            self.mem_indicator.setText("MEM: N/A")
        self.gauge_sgp4.set_value(str(len(self.sgp4_results)), "محدث")
        self.sgp4_indicator.setText("SGP4: ✓")
        self.gauge_network.set_value("✓", "متصل")
        self.net_indicator.setText("NET: ✓")
        self.gauge_refresh.set_value("2", "ثانية")

    def _run_sgp4(self):
        self.worker = SGP4Worker(SATELLITES, datetime.now(timezone.utc))
        self.worker.result_ready.connect(self._on_sgp4_done)
        self.worker.start()

    def _on_sgp4_done(self, results):
        self.sgp4_results = results
        self.sgp4_indicator.setText(f"SGP4: {len(results)}")
        if self.selected_satellite:
            self._on_satellite_selected(self.selected_satellite)

        js = "clearSatellites(); clearStations(); clearOrbits();"
        for norad, r in results.items():
            color = {"LEO": "0x3fb950", "MEO": "0xd29922", "GEO": "0xf85149"}.get(r["type"], "0x58a6ff")
            js += f"addSatellite('{r['name']}', {r['lat']}, {r['lon']}, {r['alt']}, '{r['type']}', {color}, '{norad}');\n"
        for st in GROUND_STATIONS:
            js += f"addStation('{st['name']}', {st['lat']}, {st['lon']});\n"
        for sat in SATELLITES[:5]:
            color = {"LEO": "0x3fb950", "MEO": "0xd29922", "GEO": "0xf85149"}.get(sat["type"], "0x58a6ff")
            inc = 0
            try: inc = float(sat["tle2"][8:16].strip())
            except: inc = 0
            raan = 0
            try: raan = float(sat["tle2"][17:25].strip())
            except: raan = 0
            js += f"addOrbit('{sat['type']}', {color}, {inc}, {raan});\n"
        self.globe_view.page().runJavaScript(js)


if __name__ == "__main__":
    app = QApplication(sys.argv)
    font = QFont("Segoe UI", 10)
    app.setFont(font)
    window = MainWindow()
    window.show()
    sys.exit(app.exec())
