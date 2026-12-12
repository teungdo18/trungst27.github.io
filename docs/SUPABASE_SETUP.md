# Connect the music library to Supabase

The frontend already plays bundled MP3 files and SoundCloud links. Supabase stores uploads, drafts, and the published track list. No project is connected yet — upload, sign-in, and publish need a configured project before they work end to end.

## 1. Create a project

1. Sign in to the [Supabase Dashboard](https://supabase.com/dashboard) and create a new project.
2. Pick a plan and region. Store the database password somewhere private.
3. Wait until the project finishes provisioning.

## 2. Create tables and storage

Open **SQL Editor**, paste the full contents of [`supabase/schema.sql`](../supabase/schema.sql), and run it once. The script creates:

- `music_tracks`: track metadata, mood, order, and draft/publish state.
- `music_admins`: user IDs allowed to manage the library.
- Private bucket `music-audio`, 50 MB per audio file.
- Public bucket `music-covers`, 5 MB per cover image.
- Access policies for listeners and admins.

Four seed tracks are inserted with fixed IDs. The two local MP3s still use on-site paths, so keep those files. The two SoundCloud links still stream from SoundCloud.

## 3. Create an admin account

1. Open **Authentication → Users → Add user**, create an account with your admin email and a password you choose. Confirm the email via the Dashboard option or the confirmation message.
2. If guests should not sign up, disable public registration in Authentication settings.
3. Run this SQL once, replacing `YOUR_ADMIN_EMAIL` with your admin email:

```sql
insert into public.music_admins (user_id)
select id from auth.users where email = 'YOUR_ADMIN_EMAIL'
on conflict do nothing;
```

Admin rights are checked by user ID in `music_admins` for both database and storage. Signing in with the right email in the UI alone does not grant admin access.

## 4. Fill public config

Find the **Project URL** and **publishable key** in the project API settings. Put them in [`assets/js/config.js`](../assets/js/config.js):

```js
window.TEUNG_CONFIG = Object.freeze({
  supabaseUrl: 'https://YOUR_PROJECT.supabase.co',
  supabasePublishableKey: 'sb_publishable_...'
});
```

These values are browser-public config. Do not put `sb_secret_...`, service-role keys, database passwords, or personal access tokens here. Older projects may still use an **anon** key with the same policies.

## 5. Use Library Manager

Open `/admin.html`, sign in as admin, then:

1. Choose **Upload an audio file** or **SoundCloud track or playlist**.
2. Fill in the title; artist, mood, and cover can stay empty.
3. Press **Preview** to listen.
4. **Save draft** keeps a new track as a draft; **Publish** adds it to the public library.
5. Open an existing track to edit. **Save changes** keeps the current public state. **Hide** removes it from the library but keeps the files.
6. Use the arrows to reorder. Reload the listening page to see updates.

Uploads show progress. If the connection drops, start the upload again — this version does not resume. Replacing a track’s file does not delete the old object, so storage cleanup is a separate step.

Private audio plays through time-limited URLs. After a track is hidden, listeners cannot mint new URLs; already-issued URLs may still work until they expire (up to one hour).

## Playback notes

- Default volume is 50%, then remembered per browser.
- Favorites and recently chosen tracks stay in the browser; listeners do not need an account.
- SoundCloud uses the official embed; the shared controls sync to that player’s state.
- Some SoundCloud tracks block embeds, and browsers may block autoplay. The UI offers retry and an open-original link when playback fails.
- Without cloud config, the page uses `assets/data/tracks.json`. If cloud is configured but temporarily fails, the page falls back to the bundled set and shows a notice. Admin never pretends a save succeeded.

## Official docs

- [Supabase Storage access control](https://supabase.com/docs/guides/storage/security/access-control)
- [Private file delivery](https://supabase.com/docs/guides/storage/serving/downloads)
- [Password authentication](https://supabase.com/docs/guides/auth/passwords)
- [SoundCloud Widget API](https://developers.soundcloud.com/docs/api/html5-widget)
