<div align="center">

<img src=".github/banner.svg" alt="Qiraat Ayah Map — Data, Stable" width="820">

**Convert ayah numbers from Hafs to Warsh, Qalun and the other riwayahs, and back. JSON tables for the six canonical ayah-counting systems, with each split and merge.**

</div>

Use it when building for a riwayah other than Hafs and you need to connect its ayahs to Tafsir, translations, recitations, or other resources indexed by Hafs numbering, or whenever you need to convert between ayah-counting systems.

> بيانات تربط الآيات بين مذاهب عدّ الآي الستة، وتوثّق اختلافات الترقيم ومواضع فصل الآيات وضمّها.
>
> استخدمها عندما تعمل على تطبيق برواية غير حفص وتحتاج ربط الآيات بمصادر مبنية على ترقيم حفص، مثل التفاسير والترجمات والتلاوات، أو عندما تحتاج التحويل بين أنظمة عدّ الآي المختلفة.

| | |
|---|---|
| **Package** | `@quran.ws/qiraat-ayah-map` · `0.1.1` |
| **Counting systems** | 6 madhhabs |
| **Qiraat covered** | The ten |
| **Licence** | CC BY 4.0 (the data) · MIT (the tooling) |

```sh
npm install @quran.ws/qiraat-ayah-map
```

```js
import toWarsh from '@quran.ws/qiraat-ayah-map/dist/mappings/by-rawi/hafs-to-warsh.json' with { type: 'json' }
import toHafs from '@quran.ws/qiraat-ayah-map/dist/mappings/by-rawi/warsh-to-hafs.json' with { type: 'json' }

toWarsh.surahs['2'].ayahs['255']
// { target_ayah: 253, status: 'split', splits_into: [253, 254] }: one ayah in Hafs, two in Warsh

toHafs.surahs['2'].ayahs['1']
// { hafs_ayah: 1, hafs_ayahs: [1, 2], status: 'covers_multiple' }: one ayah in Warsh, two in Hafs
```

One ayah can become two, and two can become one, so read `status` before you use a number.
[Reading the generated mappings](https://github.com/quran-ws/qiraat-ayah-map/blob/main/docs/consuming-the-mappings.md)
explains each case.

| Files in the package | What they give you |
|---|---|
| `dist/mappings/by-rawi/` | `hafs-to-warsh.json`, `warsh-to-hafs.json`, and the same pair for each rawi whose count is not the Kufan one |
| `dist/mappings/by-counting-system/` | the same tables by counting madhhab, for example `kufi-to-madani-last.json` |
| `dist/rawis/` | the count of each rawi: the one associated with the qari, and the one in the printed mushaf, where it was measured |
| `dist/surah-counts/` | the number of ayahs in each surah, by counting madhhab |

**For Al-Duri and Al-Susi, look at the mushaf that you use.** Their tables in `by-rawi/` follow the
Basri count. The King Fahd Complex mushafs of these two rawis print the First Madinan count, which is
in `by-counting-system/kufi-to-madani-first.json`.

## Which package do I need?

| You want to | Package |
|---|---|
| convert ayah numbers between Hafs and other riwayahs | [`@quran.ws/qiraat-ayah-map`](https://www.npmjs.com/package/@quran.ws/qiraat-ayah-map) |
| get the Quran text, or a JSON file of it, in seven riwayahs | [`@quran.ws/text`](https://www.npmjs.com/package/@quran.ws/text) |
| show mushaf pages in a web app | [`@quran.ws/engine`](https://www.npmjs.com/package/@quran.ws/engine) |
| play recitations, with the time of each ayah and word | [`@mp3quran/sdk`](https://www.npmjs.com/package/@mp3quran/sdk) |
| read translations, tafsir and other content from an API | [`@quranpedia/api`](https://www.npmjs.com/package/@quranpedia/api) |

## What is in here

| | |
|---|---|
| `data/` | the boundary primitives, the evidence sidecar, the counting madhhabs, and the measured printed editions |
| `dist/` | the mapping tables `npm run generate` produces from `data/` |
| `docs/` | [what code gets wrong about those tables](docs/consuming-the-mappings.md), with the entries that prove it |
| `sources/` | the works each claim is cited from |
| `scripts/` | `data/` → `dist/`, reproducible |
| `tests/` | the gates that must stay green, including the public-terminology guardrail |
| `LICENSES/` | per-file licence texts |

## The count attributed to a qāriʾ is not the count a muṣḥaf prints

`data/qiraat.json` carries `counting_system_associated_with_qari` — the madhhab
of ʿadd al-āy a qāriʾ is associated with. `data/printed-editions.json` carries
`counting_system_printed` — what a printed muṣḥaf we have actually measured
carries. Abū ʿAmr is attributed the Baṣrī count; both King Fahd Complex muṣḥafs
of his rāwīs measure onto the First Madinan count. Both facts are true, and a
join that reads one as the other gets a contradiction, so the two never share a
field. Its `printings` list gives the count of each printed muṣḥaf by id, such as
`duri-kfgqpc-1436` (6,217) and `duri-kfgqpc-1443` (6,218). See [CONTRIBUTING.md](CONTRIBUTING.md#two-counting-fields-and-which-one-to-join-on).

Issues and pull requests are welcome here. Everything that is not about *changing* this repository is on the site.
