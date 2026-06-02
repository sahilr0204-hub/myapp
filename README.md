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

