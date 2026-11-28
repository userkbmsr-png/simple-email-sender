# simple-email-sender

A simple Windows desktop email sender written in Visual Basic .NET (WinForms). It sends messages and attachments through SMTP and stores application settings, categories, and a local activity log on the user's computer.

## Features

- Send email with a subject and message body
- Attach multiple files
- Configure an SMTP server and credentials
- Support SMTP STARTTLS or an unencrypted connection
- Choose a category and mark a message for public publication using subject tags
- Load initial subject, message, and attachment data from `post.ini`
- Keep a local action log at `Documents\roSite\Aplicatii\romail.log`
- Test SMTP settings before saving them
- Build without Visual Studio using the .NET Framework command-line compiler

## Requirements

- Windows
- .NET Framework 4.0 or later
- Access to an SMTP server
- One or more attachments that are available locally

The build script uses:

```text
%WINDIR%\Microsoft.NET\Framework\v4.0.30319\vbc.exe
```

## Build

From Windows Command Prompt or File Explorer:

1. Clone or download the repository.
2. Open `build_roMail.bat` or run it from the repository directory.
3. The script compiles `roMail.vb` into `roMail.exe`.

```bat
build_roMail.bat
```

The executable is created in the repository directory alongside `roMail.vb`.

## Run

Double-click `roMail.exe`, or run it from Command Prompt:

```bat
roMail.exe
```

On the first run, the application opens its **Settings** dialog because the SMTP settings are not complete.

## Configuration

Open **Settings** using the floppy-disk button in the application.

Configure:

| Setting | Description |
|---|---|
| SMTP server | SMTP host name, for example `smtp.example.com` |
| Port | Commonly `587` for STARTTLS |
| Security | `STARTTLS` or no encryption |
| Username | Email account username or address |
| Password | Email account password |
| Recipient | The single recipient address |
| Categories | One category per line |

When **Save** is selected, the application attempts to send a test message to the configured sender address. Settings are written to disk only when the test succeeds.

Settings are stored in:

```text
%UserProfile%\Documents\roSite\Aplicatii\setari.ini
```

under the `[roMail]` section. The password is Base64-encoded in this INI file, but Base64 is **not encryption**. Do not share the file or place it in a public repository.

## Initial email file

The application reads `post.ini` from the directory containing `roMail.exe`.

```ini
[Email]
Sub=Example subject
Msg=Example message
File=C:\path\one.pdf;C:\path\two.txt
```

| Key | Description |
|---|---|
| `Sub` | Initial subject |
| `Msg` | Initial message; use `\n` for a newline |
| `File` | Semicolon-separated list of attachment paths |

The **Reset** link restores the subject, message, and attachments from `post.ini`.

## Subject tags

The application automatically parses and updates tags at the beginning of the subject:

- `[public]` marks the message for public publication
- A configured category, such as `[important]`, becomes a subject tag

Example:

```text
[public][important] Monthly announcement
```

## Logs

The application writes timestamped actions to:

```text
%UserProfile%\Documents\roSite\Aplicatii\romail.log
```

When the log exceeds 1 MB, it is renamed to `romail.log.old` and a new log is started.

## Project files

- `roMail.vb` — application source code
- `build_roMail.bat` — Windows build script
- `mail.ico` — application icon

## Security notes

- Use an SMTP account specifically created for this application where possible
- Prefer STARTTLS and port 587
- Use an app password if the mail provider requires it
- Keep `setari.ini` private
- The application does not provide end-to-end encryption

## License

No license is currently specified. Add a license file before using or distributing this project if others need explicit permission to reuse it.
