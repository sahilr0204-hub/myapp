#!/bin/bash

PROJECT_DIR="C:\Users\Administrator\Desktop"

cd "$PROJECT_DIR" || exit

git add .
git commit -m "Automated backup $(date '+%Y-%m-%d %H:%M:%S')"
git push origin main

echo "Repository updated."
