FROM python:3.12-slim

ENV PYTHONPATH=/srv
WORKDIR /srv/Expense_Tracker

COPY . .

RUN pip install --no-cache-dir -r backend/requirements.txt gunicorn

EXPOSE 8000

CMD ["gunicorn", "-b", "0.0.0.0:8000", "Expense_Tracker.backend.server:app"]
