# qt-geiger

Python scripts for interacting with GMC Geiger counters using the [pygmc](https://pypi.org/project/pygmc/) library.

## Files

- `gmc-events.py`: Continuously polls the Geiger counter and prints a "+" for each count per second (CPS).
- `gmc-test.py`: Connects to the Geiger counter, prints version info, CPM, and displays historical data as a pandas DataFrame.

## Requirements

- Python 3.7+
- [pygmc](https://pypi.org/project/pygmc/)
- [pandas](https://pandas.pydata.org/)

## Installation

Install dependencies using pip:

```sh
pip install -r requirements.txt
```

## Usage

Run the test script:

```sh
python gmc-test.py
```

Run the event script:

```sh
python gmc-events.py
```

## References

- [pygmc documentation](https://pypi.org/project/pygmc/)