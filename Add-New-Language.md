
To add a new language proceed as follow:

### Backend
1. Add the new language [ISO 639-1 code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) to `LANGUAGES` setting in `backend/src/config/env.config.ts`.
2. Create a new file *<ISO 639-1 code>.ts* in *src/lang* folder and add the translations in it.
3. Add your translations to `src/lang/i18n.ts`

### Admin Panel and Frontend
1. Add the new language [ISO 639-1 code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) and its label in `admin/src/config/env.config.ts` and `frontend/src/config/env.config.ts` in `LANGUAGES` constant.
2. Add the translations in `admin/src/lang/*.ts` and `frontend/src/lang/*.ts`.

### Mobile App
1. Add the new language [ISO 639-1 code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) and its label in `mobile/config/env.config.ts` in `LANGUAGES` constant.
2. Create a new file *<ISO 639-1 code>.ts* in `mobile/lang` folder and add the translations in it.
3. Add your translations to `mobile/lang/i18n.ts`
