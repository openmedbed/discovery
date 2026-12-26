# BPI Discovery

Free, offline scientific literature exploration from [Biophysical Inquiry](https://biophysicalinquiry.org/).

## Download

For the reader with publication records, visit [GitHub Releases](https://github.com/openmedbed/discovery/releases). Save the HTML release asset locally and open it in a modern browser. No installation or internet connection is required for searching; external publication links require internet access.

## Initial release

- 10,000 archived records; 9,791 active survey records.
- Search bibliographic and extracted scientific fields, including explicit frequency tokens.
- Filter by collection and disposition; publication notices and audit caveats are retained.

Discovery is a provisional literature navigation resource, not a systematic review, medical device, or treatment guide. Inclusion does not establish validity, efficacy or safety. Coverage is incomplete and uneven; verify against original publications. See the reader for its full limitations and source notices.

## Sources and rights

Bibliographic information includes data from the U.S. National Library of Medicine (NLM), including PubMed. NLM does not endorse BPI; distributed data may not reflect the latest source records. We gratefully acknowledge Vladimir Heiskanen and his [PBM Database](https://pbm.science/) for literature curation and permission to incorporate database-related content. Original authors and publishers retain applicable rights. Free access does not imply blanket permission to redistribute third-party material.

## Reader software license

Copyright © 2026 Michael Hawbaker. Effective December 26, 2026, BPI offers the original Discovery reader software under the [GNU General Public License](LICENSE), version 3 or (at your option) any later version (`GPL-3.0-or-later`). This covers BPI’s original HTML interface, CSS and JavaScript in [reader.html](reader.html) and the same code in the corresponding offline reader. The software comes without warranty. You may use it commercially and share modified copies under the GPL. When distributing copies, include the license, preserve notices, identify changes and provide corresponding source as required by the GPL.

### Using the source edition

[reader.html](reader.html) is editable source with no build step. Open it locally in a modern browser. Zero matches are expected because the embedded JSON array is empty. The original survey notes describe the full edition. For local testing, replace the empty array in the script element with ID `data` with a compatible JSON array you are entitled to use. Escape literal less-than signs as `\u003c` in the serialized JSON. The reader requires no external JavaScript or CSS.

The source edition derives from `BPI_Discovery_v1.0.1.html` (SHA-256 `57ddb8c1be6574b79f2001276a4d387ee2b5891be23ef7b66a7c48872e0bf5e7`). The data block was emptied and edition labels updated. Search logic is unchanged.

### Research material

The software grant excludes the publication collection, abstracts, extracted fields, summaries, classifications, third-party databases and separately authored documentation. Their existing terms and applicable rights remain in effect. Permission for BPI to incorporate material does not automatically extend to downstream redistribution. Use the code-only edition when you need the software without the collection.

Contact: biophysicalinquiry@gmail.com
