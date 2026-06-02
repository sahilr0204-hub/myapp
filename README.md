windows script

@echo off
set PROJECT_DIR=C:\Users\Administrator\Desktop
cd /d "%PROJECT_DIR%" || exit /b 1
for /f "tokens=1-3 delims=/ " %%a in ("%date%") do set TODAY=%date%
set NOW=%time%
git add .
git commit -m "Automated backup %TODAY% %NOW%"
git push
echo Repository updated.
pause



LINUX SCRIPT

#!/bin/bash

PROJECT_DIR="/root/myapp"
cd "$PROJECT_DIR" || exit
git add .
git commit -m "Automated backup $(date '+%Y-%m-%d %H:%M:%S')"
git push origin main
echo "Repository updated."
