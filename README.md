
import psycopg2
import json

# ---- PostgreSQL connection ----
import requests
import psycopg2
import json
from datetime import datetime, timedelta
from psycopg2.extras import execute_batch


# =========================
# MIXPANEL CONFIG
# =========================

SERVICE_ACCOUNT_USERNAME = "<MIXPANEL_SERVICE_ACCOUNT_USERNAME>"
SERVICE_ACCOUNT_SECRET = "<MIXPANEL_SERVICE_ACCOUNT_SECRET>"

PROJECT_ID = "<MIXPANEL_PROJECT_ID>"

# EU region
MIXPANEL_URL = "https://data-eu.mixpanel.com/api/2.0/export/"


# Date range
to_date = datetime.today().date()
from_date = to_date - timedelta(days=90)


params = {
    "project_id": PROJECT_ID,
    "from_date": str("2026-3-15"),
    "to_date": str("2026-6-15")
}


# =========================
# GET DATA FROM MIXPANEL
# =========================

response = requests.get(
    MIXPANEL_URL,
    params=params,
    auth=(
        SERVICE_ACCOUNT_USERNAME,
        SERVICE_ACCOUNT_SECRET
    ),
    timeout=120
)


print("Mixpanel Status:", response.status_code)


if response.status_code != 200:
    print("Mixpanel Error:")
    print(response.text)
    exit()


events = response.text.splitlines()

print("Events received:", len(events))


# =========================
# POSTGRES CONNECTION
# =========================

conn = psycopg2.connect(
    host="<POSTGRES_HOST>",
    port="<POSTGRES_PORT>",
    database="<POSTGRES_DATABASE>",
    user="<POSTGRES_USER>",
    password="<POSTGRES_PASSWORD>"
)

cursor = conn.cursor()


# =========================
# CREATE TABLE
# =========================

cursor.execute("""
CREATE TABLE IF NOT EXISTS mixpanel_events
(
    id SERIAL PRIMARY KEY,
    event_name TEXT,
    distinct_id TEXT,
    event_time TIMESTAMP,
    properties JSONB
)
""")


conn.commit()
cursor.execute("SELECT current_database();")
print("Database:", cursor.fetchone())

cursor.execute("SELECT COUNT(*) FROM mixpanel_events;")
print("Rows inside Python connection:", cursor.fetchone())


# =========================
# PREPARE DATA
# =========================

insert_query = """
INSERT INTO mixpanel_events
(
 event_name,
 distinct_id,
 event_time,
 properties
)
VALUES (%s,%s,%s,%s)
"""


rows = []


for event in events:

    data = json.loads(event)

    properties = data.get("properties", {})

    event_time = None

    if properties.get("time"):
        event_time = datetime.fromtimestamp(
            properties["time"]
        )


    rows.append(
        (
            data.get("event"),
            properties.get("distinct_id"),
            event_time,
            json.dumps(properties)
        )
    )


print("Rows prepared:", len(rows))


# =========================
# INSERT INTO POSTGRES
# =========================

execute_batch(
    cursor,
    insert_query,
    rows,
    page_size=5000
)


from mixpanel import Mixpanel

mp = Mixpanel("YOUR_PROJECT_TOKEN")

mp.import_data(
    "event_name",
    '{"event":"Test Event","properties":{"distinct_id":"123"}}'
)

print("Connected successfully")
