# Emma Wallpaper videos
Public hosting for Ryan's Emma live-wallpaper app. Videos are stored as
`videos/<slot>.mp4.b64` (base64 text, because the Muse GitHub connector
only pushes UTF-8 text files). The app downloads, decodes and caches them.
Raw URL pattern:
https://raw.githubusercontent.com/slippenjimmylai-boop/emma-wallpaper/main/videos/daytime.mp4.b64
Config lives on Telegraph; Emma updates it via hosting/push_config.py.
