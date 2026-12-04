# GeckoLib for Sunrise

GeckoLib 5.0.0 as a standalone Sunrise library mod: Bedrock geo models and animations, Molang, 30+ easings,
animation controllers, sound/particle/event keyframes, and entity, block entity, item and armour renderers.
It does nothing until another mod uses it.

This is the engine's reviewed port (`extras/libraries/geckolib` in sunrise-org/sunrise, carries #7173, #7375,
#7389, #7468) moved out of the SDK. Depend on it with `geckolib = "^5"` in `[dependencies]` of `sunrise-mod.toml`
and `use geckolib::...` in code.

Credits: GeckoLib by Tslat, Zigy, Witixin and Gecko (MIT); Sunrise port by the Sunrise contributors and Xmilon. See `LICENSE` and `NOTICE`.

Pinned SDK: Sunrise Dev 814d486.
