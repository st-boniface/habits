# Habits

A local-first habit tracker focused on simple check-ins rather than engagement mechanics.

![Habits in the browser](docs/preview.jpg)

## MVP contract

- Add a named habit with a weekly target of 3, 5, or 7 days.
- Mark or unmark the current day.
- See the previous seven days and progress against the weekly target.
- Remove habits and keep the full record on-device with AsyncStorage.
- No streak scoring, social feed, account, reminders, or cloud sync in this slice.

## Stored data

The AsyncStorage key predates this repository and stays, so that stored habits are not lost.

## Development

```sh
bun install
bun run start   # Expo development server
bun run verify  # tests, type check and web build
```

## License

[MIT](LICENSE)
