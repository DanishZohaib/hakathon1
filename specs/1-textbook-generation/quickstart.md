# Quickstart: AI & Humanoid Robotics Textbook Generator

## Prerequisites

- Python 3.11 or higher
- pip package manager
- Git for version control (optional but recommended)
- At least 4GB free disk space for simulation environments
- 8GB RAM recommended for complex simulations

## Installation

### 1. Clone the Repository
```bash
git clone <repository-url>
cd <repository-name>
```

### 2. Create Virtual Environment
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

Or install the core packages directly:
```bash
pip install jinja2 pyyaml requests numpy matplotlib pandoc
```

### 4. Install Simulation Environment (Choose One)

#### Option A: PyBullet (Recommended for beginners)
```bash
pip install pybullet
```

#### Option B: Gazebo (Advanced users)
Follow installation guide at http://gazebosim.org/tutorials?tut=install_ubuntu

## Basic Usage

### 1. Generate a Basic Textbook

Create a configuration file `textbook_config.yaml`:

```yaml
title: "Introduction to AI & Humanoid Robotics"
subject: "AI & Humanoid Robotics"
target_audience: "undergraduate/graduate students"
difficulty_level: "intermediate"
programming_language: "Python"
chapters:
  - title: "Introduction to Robotics"
    number: 1
    topic: "Basic concepts and history"
  - title: "Mathematical Foundations"
    number: 2
    topic: "Linear algebra and kinematics"
export_formats:
  - "pdf"
  - "docx"
simulation_environment: "PyBullet"
```

### 2. Run the Generator
```bash
python -m src.cli.main --config textbook_config.yaml --output ./generated_textbook
```

### 3. Generate with Command Line Options
```bash
python -m src.cli.main --title "AI & Robotics" --chapters 5 --output-format pdf --target-audience "undergraduate"
```

## Example Projects

### Project 1: Simple Robot Controller
Generate a textbook focusing on basic robot control:

```bash
python -m src.cli.main --subject "Robot Control Systems" --chapters 3 --labs 5 --output ./robot_control_textbook
```

### Project 2: Neural Networks for Robotics
Generate a textbook focusing on AI aspects:

```bash
python -m src.cli.main --subject "Neural Networks in Robotics" --chapters 8 --include-ai-topics --output ./nn_robotics_textbook
```

## Web Interface (Optional)

Start the web interface for interactive textbook generation:

```bash
python -m src.web.app
```

Then visit `http://localhost:8000` in your browser to use the GUI.

## Customization Options

### Adjust Difficulty Level
```bash
python -m src.cli.main --difficulty advanced --output ./advanced_textbook
```

### Include Specific Topics
```bash
python -m src.cli.main --topics "locomotion,perception,control" --output ./specialized_textbook
```

### Custom Code Examples
Add your own code examples by placing Python files in the `custom_examples/` directory before generation.

## Output Formats

The system supports multiple output formats:
- PDF: Best for printing and sharing
- DOCX: Editable format for instructors
- EPUB: For e-readers and mobile devices

## Troubleshooting

### Common Issues

**Issue**: "Module not found" errors
**Solution**: Ensure you've activated your virtual environment and installed all dependencies

**Issue**: Generation takes too long
**Solution**: Reduce the number of chapters or disable complex diagrams

**Issue**: Simulation environment not working
**Solution**: Verify your simulation environment is properly installed and accessible from Python

### Getting Help

For additional support:
- Check the documentation in the `docs/` directory
- File an issue on the GitHub repository
- Join our community forum