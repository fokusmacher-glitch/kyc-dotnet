# Windows .NET: Selfie check for KYC

Matches a new customer's selfie against the ID photo at signup. This is the Windows .NET version, written in C#.

The user takes a selfie, we compare it with the document photo and store only the score.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## Getting it running

1. Start the recognition service on port 8092.
2. Point `Reference:ImagePath` at a reference photo in `appsettings.json`, or set `Reference__ImagePath`.
3. Run `dotnet run` and open the URL it prints.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Things to know

Keep the engine files next to the built executable, or the service can't find them.

Not production code. Review the thresholds before you ship anything.
