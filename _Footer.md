indigra-repo/
│
├── src/                  # Main source files
│   ├── components/       # Common UI components
│   ├── footer/           # ✅ Your new custom footer folder
│   │   ├── footer.html   # Footer layout
│   │   ├── footer.css    # Footer styles
│   │   └── footer.js     # Optional footer scripts
│
├── docs/                 # Documentation
├── .github/              # Workflows, labels etc.
├── README.md             # Project description
# Move inside your repo
cd indigra-repo

# Make footer folder
mkdir -p src/footer

# Add sample files
echo "<footer>Indigra Industries Pvt Ltd © 2025</footer>" > src/footer/footer.html
echo "footer { text-align: center; font-size: 14px; }" > src/footer/footer.css

# Stage changes
git add src/footer/

# Commit
git commit -m "feat: add custom footer folder with base HTML & CSS"
