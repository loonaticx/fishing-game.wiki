# Database
A sqlite database is used to store the progress of registered users interacting with the Discord bot. There are four columns currently stored:

| User ID     | Discord ID  | Discord Name | FishContext |
| ----------- | ----------- | ----------- | ----------- |
| int         | int         | str         | blob       |
| Register ID (Technically the PK) | Discord uuid (Behaves like a PK)  | Friendly name   | FishContext Python Object|

# FishContext
[FishContext](https://github.com/loonaticx/fishing-game/blob/master/src/fishbase/FishContext.py) is currently a Python object that holds a lot of attributes, including ones that are relevant to the current session and ones that are stored for the long term.

Upon interaction, parts of the FishContext will be overwritten to 0, such as the current menu that the user is on, their current in-game location, the amount of fish caught in the session, etc.

While still a work in progress, a larger object, ``FISH_DATA`` is a dictionary that stores the ``FISH_GENUS`` enum as a key, and a set as the value. Each value in the set is a dictionary holding a ``FISH_SPECIES`` as a key and a list of lists as a value.
```python
  _FISH_DATA: dict = {
        FISH_GENUS_1: set(
            FISH_SPECIES_1: [
                [SMALLEST_WEIGHT: int, LARGEST_WEIGHT: int], [caughtrod1, caughtrod2, caughtrod3],
                [other personal data entries go here]
            ],
        )
    }
```
Example:
```python
FISH_DATA: dict = {
  NURSE_SHARK: set(
    CLARA_NURSE_SHARK: [
         [SMALLEST_WEIGHT, LARGEST_WEIGHT],
         [0, 0, 0, 2, 3],  # 0 Twig, 0 Bamboo, 0 Hardwood, 2 Steel, 3 Gold
    ],
    FLORENCE_NURSE_SHARK: [
         [SMALLEST_WEIGHT, LARGEST_WEIGHT],
         [0, 0, 0, 0, 1],  # 0 Twig, 0 Bamboo, 0 Hardwood, 0 Steel, 1 Gold
    ]
  ),
  BALLOON_FISH: set(
    WEATHER_BALLOON_FISH: [
         [SMALLEST_WEIGHT, LARGEST_WEIGHT],
         [0, 0, 0, 2, 3],
    ],
    RED_BALLOON_FISH: [
         [SMALLEST_WEIGHT, LARGEST_WEIGHT],
         [0, 0, 0, 0, 1],
    ]
  )
}

```


To check the user's fish records, we have a ``register_fish_record`` method:
```python
    def register_fish_record(self, genus, species, weight):
        """
        register fish & its vitals to player's fish history, avoid short-term stuff like adding to fish bucket
        FISH_DATA is only for checking if the player has ever caught such fish yet
        """
        genus_entry = self.FISH_DATA.get(genus)  # type: set
        if not genus_entry:
            # new genus, cool! let's add an entry to the db real quick
            self.FISH_DATA[genus] = dict()
        species_entry = self.FISH_DATA[genus].get(species)
        if not species_entry:
            # NEW SPECIES! Set default weights for 'em
            # small hack for min weight upon new species:
            species_entry = [[weight, 0]]
            self.NEW_SPECIES = True
        else:
            self.NEW_SPECIES = False

        # check to see if this fish's weight is a new record for either smallest or largest entry
        minWeight, maxWeight = species_entry[0]
        # check if there's a change in fish data for the weight records, indicating a new record:
        self.NEW_RECORD = (minWeight > weight) or (maxWeight < weight)

        species_entry[0][0] = min(minWeight, weight)
        species_entry[0][1] = max(maxWeight, weight)

        self.FISH_DATA[genus][species] = species_entry
```

## Syncing To Database
Since the entire FishContext object is currently synced to the database and that it holds data only relevant to the current session, we do not make database sync calls with each action the user makes. Instead, we use a decorator to signify which values call the database for an update:
```python
    def _sync_db(func):
        """
        Decorator to indicate that the SETTER method should call an update to the active database after setting.
        Use this for attributes that should always be in sync with the database.
        static method
        """
        def wrapper(cls, id):
            # execute the root method
            func(cls, id)

            # post-execution operations:
            # update database entry by inserting itself
            if FishInternal.db and hasattr(FishInternal.db, 'updateContext'):
                FishInternal.db.updateContext(cls.disid, cls)

        return wrapper
```
In DatabaseManager module:
```python
def updateContext(disid, context):
    session.execute(
        update(User).where(User.disid == disid).values(context = context)
    )
    session.commit()
```

## Flaws
Ideally, FishContext should *not* be a blob stored in the database, as it may be susceptible to having all its contents overwritten from an error. It's not a good idea to send/receive the entire data stored for the user each time a request is made.