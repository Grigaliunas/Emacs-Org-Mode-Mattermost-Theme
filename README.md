# Mattermost Theme — Emacs Org Mode

## Files
- Theme JSON: `mattermost/Emacs-Org-Mode/Emacs-Org-Mode.json`

## Import (web/desktop)
1. Open **Settings** (gear icon).
2. Go to **Display → Theme**.
3. Select **Custom Theme**.
4. Paste the JSON from `Emacs-Org-Mode.json` into the **Copy and paste to share theme colors** field.
5. Select **Save**.

## Theme values
Copy/paste this JSON:

```json
{
  "sidebarBg": "#1c1c1c",
  "sidebarText": "#c0c0c0",
  "sidebarUnreadText": "#f0dfaf",
  "sidebarTextHoverBg": "#282828",
  "sidebarTextActiveBorder": "#7cb8bb",
  "sidebarTextActiveColor": "#8cd0d3",
  "sidebarHeaderBg": "#383838",
  "sidebarTeamBarBg": "#343434",
  "sidebarHeaderTextColor": "#7cb8bb",
  "onlineIndicator": "#6fb86f",
  "awayIndicator": "#f0dfaf",
  "dndIndicator": "#cc9393",
  "mentionBg": "#f0dfaf",
  "mentionBj": "#f0dfaf",
  "mentionColor": "#1c1c1c",
  "centerChannelBg": "#282828",
  "centerChannelColor": "#d0d0d0",
  "newMessageSeparator": "#8cd0d3",
  "linkColor": "#93e0e3",
  "buttonBg": "#7cb8bb",
  "buttonColor": "#1c1c1c",
  "errorTextColor": "#cc9393",
  "mentionHighlightBg": "#2f2f2f",
  "mentionHighlightLink": "#93e0e3",
  "codeTheme": "monokai"
}
```

## Code theme (syntax highlighting)
`codeTheme` is set to `"monokai"`.

Mattermost code block themes referenced in Mattermost docs include:
- `github`
- `solarized-dark`
- `solarized-light`
- `monokai`

## Notes
- Custom themes can be disabled by your system admin (the Custom Theme UI can be hidden).


