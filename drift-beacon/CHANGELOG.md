# 0.4.3

Update the hub first, then refresh the plugin catalogue and install **GPT Live 0.1.8**. If you are upgrading from before hub 0.4.1 or GPT Live 0.1.4, read the backup and migration notes below before updating.

Gleam can save requested changes immediately, including editing an existing schedule in place. Ask for a draft if you want to review it first. Destructive actions such as deleting a schedule still require confirmation.

The updated mobile app shows the saved item during the call. Choose **Edit** to make another change or **Done** to dismiss it. The mobile update ships separately.

# 0.4.2

You can edit a pending activity, category or schedule by touch and voice in the same call. GPT Live receives your edits quietly. Each revision needs fresh approval.

Update the hub first, then refresh the plugin catalogue and install **GPT Live 0.1.6**. The editable forms require a mobile build with shared draft support. If you are upgrading from before hub 0.4.1 or GPT Live 0.1.4, read the backup and migration notes below before updating.

# 0.4.1

**Before updating the hub or plugins, take a full Home Assistant backup.** If you use GPT Live, copy any saved notes and commitments you want to keep. GPT Live 0.1.4 clears them on first use. Settings and manual modes are preserved.

The hub now sends plugins and Home Assistant one ordered set of events per action. This release also restores the dashboard’s automatic HTTPS redirect.

## Upgrade together

1. Update the hub to 0.4.1.
2. If you use the Home Assistant integration, install **Drift Beacon 0.3.2** from HACS and restart Home Assistant. Integration 0.3.1 cannot subscribe to this hub.
3. Update any installed plugins from the catalogue. The matching versions are GPT Live 0.1.4, Gemini Live 0.1.5, Cartridge Player 0.1.2, Magic Cube 0.1.1, Nanoleaf 0.1.1 and SIP Phone 0.1.1. Older builds may fail to load or miss events.

## Mobile 1.2.0

Tracking and pins still sync. Changes made on this phone do not trigger live plugin or Home Assistant actions and may leave Live Activities on other devices out of date. Use the hub’s dashboard for those actions until you update to mobile 1.2.1 or later. The mobile update ships separately.
