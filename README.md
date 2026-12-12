# Driver identity check on Windows .NET

Confirms the driver who starts a rideshare shift. This repo is the Windows .NET version (C#).

The driver takes a selfie at shift start, matched to the account photo, with liveness on.

The face matching runs through the FaceOnLive SDK, so photos never leave your device or server.

## Build and run

1. Start the recognition service on port 8092.
2. Point `Reference:ImagePath` at a reference photo in `appsettings.json`, or set `Reference__ImagePath`.
3. Run `dotnet run` and open the URL it prints.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Gotchas

Keep the engine files next to the built executable, or the service can't find them.

## See also

I trimmed this down from the FaceOnLive [idv-agent](https://github.com/faceonlive/idv-agent); grab that if you want the complete version.

If the scores look strange, the SDK docs are the place to start.
