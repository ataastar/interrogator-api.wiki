# DB migration
## word_type_link
`word_type_link` data shall be migrated into `translation_link`.
* `word_type_from` shall link to `translation_from.translation_from_id` instead of the `phrase.phrase_id` (new record shall be created)
* `word_type_form_phrase` shall link to `translation_to.translation_to_id` instead of the `phrase.phrase_id` (new record shall be created)