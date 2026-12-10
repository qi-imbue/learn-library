**`reason`** says why the record or field is reported. Eleven of the values are about a record's content, found while reading or drawing it: [[cite:problems_rs]]

| `reason` | meaning |
|---|---|
| `undeserializable` | the stored payload would not deserialize |
| `no_identity` | no usable identity to key the record on |
| `coercion_failed` | a field failed its declared type conversion |
| `uncovered_type` | a value of a type the contract does not cover |
| `unsupported_json` | a piece the renderer cannot draw, shown as raw JSON |
| `deliberate_loss` | a deliberate lossy rule fired; `rule` names it |
| `render_failed` | the projection failed on this record this run |
| `no_document` | a unit produced no document; an earlier one is kept |
| `blob_missing` | an attachment's stored bytes are gone |
| `no_picture` | no picture to read, so it is not in search by meaning |
| `not_decoded` | a picture format the model's decoder cannot read |
