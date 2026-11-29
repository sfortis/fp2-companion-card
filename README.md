# FP2 Companion Card

This card is now part of
[Aqara FP2 Companion](https://github.com/sfortis/fp2-companion). Since
version 2.1.0 the integration brings the card itself, so the card and the
integration always come from the same release. This repository is archived
and gets no more updates.

## Moving to the Built-in Card

1. Update **Aqara FP2 Companion** to 2.1.1 or later in the Marketplace (HACS
   before Home Assistant 2026.11) and restart Home Assistant.
2. Remove **FP2 Companion Card** in the Marketplace. This also removes its
   dashboard resource.
3. Reload the browser.

Dashboards keep working, because the card's type,
`custom:fp2-companion-card`, stays the same. Until the separate card is
removed, Home Assistant shows a repair that says what to remove, and the
browser already uses the integration's copy.

## License

MIT
