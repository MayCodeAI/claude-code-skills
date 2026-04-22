---
name: fetch-x
description: Pobierz dane o poście lub profilu z platformy X (Twitter/x.com). Używaj automatycznie gdy użytkownik wklei link z x.com lub twitter.com.
---

Użytkownik wkleił link do platformy X (Twitter): $ARGUMENTS

Wykonaj następujące kroki:

1. Przeanalizuj URL i określ jego typ:
   - **Post/Tweet** — URL zawiera `/status/` (np. `https://x.com/username/status/123456`)
   - **Profil** — URL prowadzi do profilu użytkownika (np. `https://x.com/username`)

2. Wyciągnij z URL:
   - `username` — nazwa użytkownika (bez @)
   - `tweet_id` — ID posta (tylko dla postów)

3. Wywołaj odpowiednie API fxTwitter przez WebFetch:
   - **Post**: `https://api.fxtwitter.com/{username}/status/{tweet_id}`
   - **Profil**: `https://api.fxtwitter.com/{username}`

4. Wyświetl pobrane dane w czytelnym formacie:

   Dla **posta**:
   - Treść tweeta
   - Autor (@username, nazwa wyświetlana)
   - Data publikacji
   - Statystyki: polubienia, retweety, odpowiedzi, wyświetlenia, cytowania
   - Link do posta

   Dla **profilu**:
   - Nazwa i @username
   - Bio
   - Liczba obserwujących i obserwowanych
   - Liczba tweetów
   - Data dołączenia

5. Jeśli URL jest nieprawidłowy lub nie pochodzi z x.com / twitter.com, poinformuj o tym użytkownika.
