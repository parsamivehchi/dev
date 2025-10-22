# Python Data Science Cloud Environment

This cloud environment provides a comprehensive setup for Python data science, visualization, and statistical analysis.

## Included Libraries

### Core Data Science
- **NumPy**: Numerical computing with arrays
- **Pandas**: Data manipulation and analysis
- **SciPy**: Scientific computing and technical computing

### Visualization
- **Matplotlib**: Comprehensive plotting library
- **Seaborn**: Statistical data visualization
- **Plotly**: Interactive graphing library
- **Bokeh**: Interactive visualization library
- **Altair**: Declarative statistical visualization

### Statistics & Analysis
- **Statsmodels**: Statistical modeling and econometrics
- **Pingouin**: Statistical analysis toolbox

### Machine Learning
- **Scikit-learn**: Machine learning algorithms
- **XGBoost**: Gradient boosting framework
- **LightGBM**: Gradient boosting framework

### Interactive Computing
- **Jupyter**: Interactive notebooks
- **JupyterLab**: Next-generation notebook interface
- **IPython**: Enhanced interactive Python shell

### Data Formats
- **openpyxl**: Excel file handling
- **PyArrow**: Apache Arrow Python bindings
- **SQLAlchemy**: SQL toolkit and ORM

## Environment Variables

Edit `.env` file to customize your environment:
- `PYTHONUNBUFFERED`: Enable unbuffered Python output
- `MPLBACKEND`: Matplotlib backend (set to 'Agg' for non-interactive)
- `JUPYTER_ENABLE_LAB`: Enable JupyterLab by default
- Add your custom API keys and configuration

## Usage

The environment is automatically configured when you use Claude Code with cloud environments enabled.

## Network Access

This environment supports trusted network access for:
- Downloading datasets
- API calls to data sources
- Web scraping (when ethical and legal)
- Package installations

## Customization

To add more packages:
1. Edit `requirements.txt`
2. Rebuild the environment

To modify system dependencies:
1. Edit `Dockerfile`
2. Rebuild the environment
