# Windows .NET example: loan applicant selfie

Checks the applicant during an online loan form. I put this together in C# for Windows .NET.

The applicant records a short selfie. Scores go into the application record next to the document checks.

The matching runs in the FaceOnLive SDK, so the images stay on your own device or server.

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

Feel free to copy any of this into your own project.
