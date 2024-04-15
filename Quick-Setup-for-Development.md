To quickly set up SkinVestigatorAI for development, follow these steps
(Requires Python >=3.9<=3.11):

1. **Upgrade Your Packaging Tools:**
   Ensure your `pip` and `setuptools` are up-to-date by running:
   ```bash
   python -m pip install --upgrade pip setuptools
   ```

2. **Install SkinVestigatorAI:**
   In the project directory, install the project in editable mode with:
   ```bash
   python -m pip install -e .[testing]
   ```

3. **Run the Application:**
   Start the application with auto-reloading using:
   ```bash
   pserve development.ini --reload
   ```


