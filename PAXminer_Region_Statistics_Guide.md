# PAXminer Region Statistics Guide

This guide explains how region owners can run PAXminer statistics for their F3 region using the monthly charter scripts.

## Prerequisites

Before running PAXminer statistics, you need:

1. **Database Credentials**: Access to your region's AWS MySQL database
2. **Slack App Token**: Bot token with appropriate permissions (format: `xoxb-XXXX-XXXX-XXXXXXXXXX`)
3. **1st-F Channel ID**: Your region's main announcement channel ID (format: `C07XXXXXXX`)
4. **PAXminer Installation**: Local PAXminer repository with Python virtual environment

## Setup Steps

### 1. Set Up Python Virtual Environment

First, create and activate a Python virtual environment for PAXminer:

```bash
# Navigate to PAXminer directory
cd PAXminer

# Create virtual environment
python3 -m venv paxminer-venv

# Activate virtual environment
source paxminer-venv/bin/activate  # On macOS/Linux
# or
paxminer-venv\Scripts\activate     # On Windows
```

### 2. Install Required Dependencies

Install the required Python packages:

```bash
# Make sure virtual environment is activated
pip install --upgrade pip
pip install -r requirements.txt
```

**Required packages include:**
- pandas (data manipulation)
- matplotlib (chart generation)  
- pymysql (MySQL database connection)
- slack-sdk (Slack API integration)
- configparser (configuration file parsing)
- datetime (date/time handling)

### 3. Configure Database Credentials

First, create your credentials file from the template:

```bash
cp config/credentials_template.ini config/credentials.ini
```

Then edit `config/credentials.ini` with your region's database information:

```ini
[aws]
host = your-database-host.rds.amazonaws.com
port = 3306
user = your-db-username
password = your-db-password
db = your-region-schema-name
```

**Note:** Ignore the template comment line and [slack] section at the top of the file - only the [aws] section is needed for these statistics scripts.

### 4. Verify Directory Structure

Ensure these directories exist:
- `plots/[your-region-name]/` - For generated chart images
- `logs/[your-region-name]/` - For execution logs

If missing, create them:
```bash
mkdir -p plots/your-region-name
mkdir -p logs/your-region-name
```

## Running Statistics Scripts

Navigate to the monthly_charts directory for all commands:
```bash
cd monthly_charts
```

### Script 1: PAXcharter (Individual Attendance Charts)

Sends personalized attendance charts to each PAX member via direct message.

**Command:**
```bash
../paxminer-venv/bin/python PAXcharter.py [DB_NAME] [SLACK_TOKEN]
```

**Example:**
```bash
../paxminer-venv/bin/python PAXcharter.py f3southsandiego xoxb-XXXX-XXXX-XXXXXXXXXX
```

**What it does:**
- Queries all Slack users in your workspace
- Generates bar charts showing each PAX's monthly attendance by AO
- Sends personalized charts via Slack DM with motivational message
- Creates log files tracking message delivery

**Expected Output:**
- Individual charts sent to PAX members who attended at least 1 workout
- Charts saved to `plots/[region]/[user_id]_[month][year].jpg`
- Logs created in `logs/[region]/PAXcharter.log`

### Script 2: QCharter (Q Leadership Charts)

Shows who has been stepping up to lead (Q) workouts.

**Command:**
```bash
../paxminer-venv/bin/python Qcharter.py [DB_NAME] [SLACK_TOKEN] [REGION_NAME] [FIRSTF_CHANNEL]
```

**Example:**
```bash
../paxminer-venv/bin/python Qcharter.py f3southsandiego xoxb-XXXX-XXXX-XXXXXXXXXX f3southsandiego C07S0V2RRB2
```

**What it does:**
- Generates Q leadership charts for each individual AO
- Sends individual AO charts to respective AO channels
- Creates region-wide Q summary chart
- Sends region summary to 1st-F channel

**Expected Output:**
- Individual AO Q charts sent to each AO's Slack channel
- Region-wide Q summary sent to 1st-F channel
- Charts saved to `plots/[region]/Q_Counts_[ao]_[month][year].jpg`

### Script 3: Region Leaderboard (Region-wide Attendance Rankings)

Shows top 20 posters across all AOs for the month and year-to-date.

**Command:**
```bash
../paxminer-venv/bin/python Leaderboard_Charter.py [DB_NAME] [SLACK_TOKEN] [REGION_NAME] [FIRSTF_CHANNEL]
```

**Example:**
```bash
../paxminer-venv/bin/python Leaderboard_Charter.py f3southsandiego xoxb-XXXX-XXXX-XXXXXXXXXX f3southsandiego C07S0V2RRB2
```

**What it does:**
- Generates monthly leaderboard (top 20 posters for current month)
- Generates year-to-date leaderboard (top 20 posters for the year)
- Sends both charts to 1st-F channel

**Expected Output:**
- Monthly leaderboard chart sent to 1st-F channel
- YTD leaderboard chart sent to 1st-F channel
- Charts saved to `plots/[region]/PAX_Leaderboard_[region][month][year].jpg`

### Script 4: AO Leaderboard (Individual AO Rankings)

Shows top 20 posters for each individual AO.

**Command:**
```bash
../paxminer-venv/bin/python LeaderboardByAO_Charter.py [DB_NAME] [SLACK_TOKEN] [REGION_NAME] [FIRSTF_CHANNEL]
```

**Example:**
```bash
../paxminer-venv/bin/python LeaderboardByAO_Charter.py f3southsandiego xoxb-XXXX-XXXX-XXXXXXXXXX f3southsandiego C07S0V2RRB2
```

**What it does:**
- Generates monthly and YTD leaderboard charts for each individual AO
- Sends AO-specific charts to respective AO channels
- Shows top 20 posters within each AO

**Expected Output:**
- Monthly and YTD leaderboard charts sent to each AO's channel
- Charts saved to `plots/[region]/PAX_Leaderboard_[ao][month][year].jpg`

## Complete Monthly Statistics Run

To run all statistics for your region in sequence:

```bash
cd monthly_charts

# 1. Individual PAX attendance charts
../paxminer-venv/bin/python PAXcharter.py [DB_NAME] [SLACK_TOKEN]

# 2. Q leadership charts
../paxminer-venv/bin/python Qcharter.py [DB_NAME] [SLACK_TOKEN] [REGION_NAME] [FIRSTF_CHANNEL]

# 3. Region-wide leaderboards
../paxminer-venv/bin/python Leaderboard_Charter.py [DB_NAME] [SLACK_TOKEN] [REGION_NAME] [FIRSTF_CHANNEL]

# 4. AO-specific leaderboards
../paxminer-venv/bin/python LeaderboardByAO_Charter.py [DB_NAME] [SLACK_TOKEN] [REGION_NAME] [FIRSTF_CHANNEL]
```

## Parameter Reference

| Parameter | Description | Example |
|-----------|-------------|---------|
| `DB_NAME` | Your region's database schema name | `f3southsandiego` |
| `SLACK_TOKEN` | Your Slack app bot token | `xoxb-XXXX-XXXX-XXXXXXXXXX` |
| `REGION_NAME` | Your region name for display | `f3southsandiego` |
| `FIRSTF_CHANNEL` | Your 1st-F channel ID | `C07S0V2RRB2` |

## Finding Your Channel IDs

### Method 1: Right-click in Slack
1. Right-click on any channel name in Slack
2. Select "Copy link"
3. The channel ID is at the end: `https://your-workspace.slack.com/archives/C07S0V2RRB2`

### Method 2: Slack API
Use the Slack API `conversations.list` method with your bot token.
