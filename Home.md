# Introduction
TrackerGG Library is an API-Wrapper for [TrackerGG](https://tracker.gg)

Visit [TrackerGG Developers](https://tracker.gg/developers) to get API Key

# Quick Example
```py
import TrackerGG
import asyncio


client = TrackerGG.CSGOClient("YOUR_API_KEY")

profile = asyncio.run(client.get_profile("PLAYER_NAME OR ID"))

print(profile.segments[0].stats.time_played)
```
## **Output**
```
Name : Time Played
Value : 1,236h
Percentile : 84.0
```
