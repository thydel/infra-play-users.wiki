# Start with simple usage session

Not a real doc, but should be helpful

# Ensure user keys conforms to data

This will add any missing `present` keys and removes `absent` ones,
but currently has no option to show or remove unexpected keys.

```
user-set-keys.yml -l $node -e trigram=$trigram
```

# Create user

```
user-create.yml -l $node -e trigram=$trigram
```

# Put user in his groups

This will not remove user from other groups

```
user-etc-groups-add.yml -l $node -e trigram=$trigram
```

# Let users sessions be captured via sudosh

```
user-sudosh.yml -l $group
```

# Let one user sessions be captured via sudosh

```
user-sudosh.yml -l $node -e user=$login
```
