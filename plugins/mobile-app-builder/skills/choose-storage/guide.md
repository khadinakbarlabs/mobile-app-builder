---
name: "choose-storage"
description: "Decide storage layer for an Expo app: expo-sqlite + drizzle vs MMKV vs SecureStore vs AsyncStorage vs Zustand persist. Use when the user says 'storage', 'database', 'where to save data', 'AsyncStorage vs MMKV', 'expo-sqlite'."
---

# Choose Storage

Pick the right Expo storage primitive.

## Decision tree
- **Tokens, passwords, API keys** → expo-secure-store (Keychain on iOS)
- **Tiny preferences (<10 keys)** → AsyncStorage or Zustand persist
- **Fast key/value (>10 keys, frequent reads)** → MMKV (`react-native-mmkv`)
- **Structured data, complex queries** → expo-sqlite + drizzle-orm
- **Large blobs / images** → expo-file-system
- **Cross-device sync** → CloudKit private DB (requires native bridge or expo-cloud-storage if available)

## expo-secure-store
```ts
import * as SecureStore from 'expo-secure-store';
await SecureStore.setItemAsync('authToken', token);
```

Here `token` is an explicit value from the consuming app's sign-in flow. Retrieval belongs to that app's session adapter, with missing-value, invalidation and sign-out tests; follow [the SecureStore API](https://docs.expo.dev/versions/latest/sdk/securestore/) for the project's SDK. The plugin never extracts an installer's stored credentials or a real app session for diagnostics.

## MMKV
Add `react-native-mmkv` with the project's package manager.

```ts
import { MMKV } from 'react-native-mmkv';
export const storage = new MMKV();
storage.set('user.id', '123');
const id = storage.getString('user.id');
```
~30x faster than AsyncStorage. Sync API.

## expo-sqlite + drizzle
Add `expo-sqlite` with [Expo's install command](https://docs.expo.dev/more/expo-cli/#install) so versions match the SDK.
Add `drizzle-orm` with the project's package manager.
Add `drizzle-kit` as a dev dependency with the project's package manager.

```ts
import { drizzle } from 'drizzle-orm/expo-sqlite';
import * as SQLite from 'expo-sqlite';

const sqlite = SQLite.openDatabaseSync('app.db');
export const db = drizzle(sqlite);
```

## ABSOLUTE NO
- Never store auth tokens in AsyncStorage or MMKV (no encryption at rest)
- Never put images in expo-sqlite (use expo-file-system)
- Don't pick CoreData via native bridge unless you specifically need NSPersistentCloudKitContainer features
