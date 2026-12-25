# COVID-19 dashboard

Cloud assignment: a Flask app that charts total COVID-19 cases and deaths by US state with Plotly, using the Covid Act Now API.

## Run it

```bash
pip install -r requirements.txt
export COVID_ACT_NOW_API_KEY=your-key
python main.py
```

Never commit the key. When deploying, set `COVID_ACT_NOW_API_KEY` in the host's settings.
