1. In the `team` application, modify `loadfixtures.py` according to what you want
2. Run `loadfixtures.py` to write to `fixtures/fixtures.json`
3. Clear current data base of `Team` and `Player` objects by running `python manage.py clearteamobjs`
4. Load new fixtures by running `python manage.py loaddata fixtures.json`