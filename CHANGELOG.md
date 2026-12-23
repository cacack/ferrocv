# Changelog

## [0.12.0](https://github.com/cacack/ferrocv/compare/v0.11.0...v0.12.0) (2026-12-20)


### ⚠ BREAKING CHANGES

* **classic:** the default PDF theme (classic) now paginates differently. Entries no longer move whole to the next page; a short entry may split between highlights, with its title kept beside the first line of body.
* **themes:** the fantastic-cv, modern-cv, and basic-resume adapters render differently: new contact entries, "Present" for ongoing roles, a GPA bullet, and no empty separators or labels.
* **render:** default `--format text` output (text-minimal) no longer has a blank line between every line; blank lines now appear only between sections and entries.
* `render` now exits 2 for a bundled theme in a format it does not support (e.g. `--theme classic --format html`, any adapter in HTML, `html-minimal` in PDF or text), and for PDF or text output with no text. Library: `Theme` gains a required `formats` field, and `compile_pdf`/`compile_theme`/`compile_text` return an error for a document with no text.
* `compile_theme_resolved`, `compile_text_resolved`, and `compile_html_resolved` now return `Rendered<T>` (`output` plus

### Bug Fixes

* address review findings for text line grouping ([354e32c](https://github.com/cacack/ferrocv/commit/354e32c7630daa0df25419e82cc461ea382849c3))
* **classic:** let entries taller than a page flow instead of clipping ([efe7ea6](https://github.com/cacack/ferrocv/commit/efe7ea6434175b18a8936898d7d3153cfe99585d))
* **deps:** bump url and serde_json past new RUSTSEC advisories ([4ee1fe6](https://github.com/cacack/ferrocv/commit/4ee1fe68fcfb3e05eff916cd6f3a2a0bb3436bcc))
* escape control characters in render warnings and errors ([2ee7871](https://github.com/cacack/ferrocv/commit/2ee7871cff665b388f16b20355f709f4bff84937)), refs [#319](https://github.com/cacack/ferrocv/issues/319)
* reject theme/format pairs that would render incomplete output ([8121052](https://github.com/cacack/ferrocv/commit/812105248eae6bf8f1dcfd90e4d053411804ada5)), refs [#289](https://github.com/cacack/ferrocv/issues/289)
* render schema-valid documents with sparse entries in every adapter ([0fc7854](https://github.com/cacack/ferrocv/commit/0fc7854f30f874307931dee937a9d61881576460)), refs [#291](https://github.com/cacack/ferrocv/issues/291)
* **render:** fail when an HTML render has no visible body text ([20a5a7e](https://github.com/cacack/ferrocv/commit/20a5a7e63ccb8a8fb62451d8c1a6ebcc2f2866ff)), refs [#320](https://github.com/cacack/ferrocv/issues/320)
* **render:** group text extraction into real lines in reading order ([9627091](https://github.com/cacack/ferrocv/commit/9627091896b578028d1d751c342680f46d9641ce)), refs [#292](https://github.com/cacack/ferrocv/issues/292)
* surface Typst warnings on stderr instead of discarding them ([c93969f](https://github.com/cacack/ferrocv/commit/c93969f6b356ce45bbf278025cbc710a16c103dc))
* **text:** separate runs that overlap instead of abutting ([b602601](https://github.com/cacack/ferrocv/commit/b602601d3ffe47a05cc9e465f082dbb5a1a224cd)), refs [#321](https://github.com/cacack/ferrocv/issues/321)
* **themes:** anchor URL scheme detection in adapter link targets ([71ee8c8](https://github.com/cacack/ferrocv/commit/71ee8c84f0153204a2064e806e9ab7303b7a066f)), refs [#322](https://github.com/cacack/ferrocv/issues/322) [#300](https://github.com/cacack/ferrocv/issues/300)
* **themes:** link adapter URLs to their source and map dropped fields ([ae11a32](https://github.com/cacack/ferrocv/commit/ae11a32ee4904881e7ffea7f9bb2f7571d3bf5a3))

## [0.11.0](https://github.com/cacack/ferrocv/compare/v0.10.1...v0.11.0) (2026-10-05)


### Features

* **projection:** stamp meta.x-audience on --audience cuts ([c2359f3](https://github.com/cacack/ferrocv/commit/c2359f36ef53018323320a865ad78eb1482dcadc)), closes [#247](https://github.com/cacack/ferrocv/issues/247)

## [0.10.1](https://github.com/cacack/ferrocv/compare/v0.10.0...v0.10.1) (2026-10-04)


### Bug Fixes

* **release:** include assets/scaffold in the published crate ([38e660e](https://github.com/cacack/ferrocv/commit/38e660ed14004b842770ac0a201fec30a8dc7bf4)), closes [#259](https://github.com/cacack/ferrocv/issues/259)

## [0.10.0](https://github.com/cacack/ferrocv/compare/v0.9.1...v0.10.0) (2026-10-04)


### Features

* **projection:** add --collapse-before to collapse old roles to one-liners ([4ca7e08](https://github.com/cacack/ferrocv/commit/4ca7e08063f72b24827d277676ca6cc535f257c5)), closes [#196](https://github.com/cacack/ferrocv/issues/196)
* **projection:** cap bullets per section with --max-bullets SECTION=N ([c2c2445](https://github.com/cacack/ferrocv/commit/c2c244555b352f477ee7495f1c18c0ed0cdbfd85)), closes [#256](https://github.com/cacack/ferrocv/issues/256)


### Bug Fixes

* **projection:** reject an --audience that no tag in the master uses ([a11d644](https://github.com/cacack/ferrocv/commit/a11d6442fd3cf1da3911855b58bf42f519da4ae6)), closes [#246](https://github.com/cacack/ferrocv/issues/246)

## [0.9.1](https://github.com/cacack/ferrocv/compare/v0.9.0...v0.9.1) (2026-10-02)


### Bug Fixes

* **classic:** keep entries together across page breaks ([3bafebf](https://github.com/cacack/ferrocv/commit/3bafebfe5d3f7ed8815870f4084d277c3a818481))
* **deps:** bump rustls to 0.23.45 for RUSTSEC-2026-0285 ([ca8f173](https://github.com/cacack/ferrocv/commit/ca8f173459ac69c944576e1a0f8f3a693a8f304e))
* **deps:** clear RustSec advisories blocking CI ([043a974](https://github.com/cacack/ferrocv/commit/043a9743b8e4da8bddee7ae2c6e2035b6e60a75c))

## [0.9.0](https://github.com/cacack/ferrocv/compare/v0.8.0...v0.9.0) (2026-06-26)


### Features

* **themes:** add PDF-first native theme `classic` ([e5a1858](https://github.com/cacack/ferrocv/commit/e5a1858f1e48b07552122db08283ae535ecd33a1))
* **themes:** add themes new scaffold command ([c936925](https://github.com/cacack/ferrocv/commit/c936925fc12d2433d6f14fab289b2eab21a10c8c))
* **themes:** default PDF rendering to the classic theme ([c6ad3c3](https://github.com/cacack/ferrocv/commit/c6ad3c39a6efd36fd0c0bf5d4c4540a14e5dd8d2))
* **themes:** surface x- extension fields in the native theme prelude ([01a9cbd](https://github.com/cacack/ferrocv/commit/01a9cbdea0acedafe7f27c0affac7c61b96b5a88))


### Bug Fixes

* **themes:** reject leading-hyphen scaffold names; lint README example ([c28b518](https://github.com/cacack/ferrocv/commit/c28b5182b420d55499a38edb75ffef60f5ac6c1d))

## [0.8.0](https://github.com/cacack/ferrocv/compare/v0.7.0...v0.8.0) (2026-06-15)


### Features

* add mechanical projection filters and tailor subcommand ([3c4e527](https://github.com/cacack/ferrocv/commit/3c4e5270e97dd259524f0d44f245bbc6c8a50888))
* **projection:** add curated --audience selection over x-ferrocv tags ([17a4be3](https://github.com/cacack/ferrocv/commit/17a4be3c2e8088b138be1d412a3038a2fc239933)), closes [#149](https://github.com/cacack/ferrocv/issues/149)

## [0.7.0](https://github.com/cacack/ferrocv/compare/v0.6.0...v0.7.0) (2026-06-01)


### Features

* **render:** resolve cached @preview/... imports from theme source ([2a7c71e](https://github.com/cacack/ferrocv/commit/2a7c71e2da55b5e6bded7aac1685356e11b236af))

## [0.6.0](https://github.com/cacack/ferrocv/compare/v0.5.0...v0.6.0) (2026-05-11)


### Features

* **cli:** `ferrocv themes install <spec>` subcommand ([bfe9920](https://github.com/cacack/ferrocv/commit/bfe9920309b54901f0cb5e40c6c80cba7cd81dd7))
* **cli:** default --format html to html-minimal theme ([4b01e3d](https://github.com/cacack/ferrocv/commit/4b01e3d24981e9d486d076f94339f70f71edd191)), closes [#64](https://github.com/cacack/ferrocv/issues/64)
* **install:** add transitive @preview/ dep scanner and recursive resolver ([e221457](https://github.com/cacack/ferrocv/commit/e221457d4fcdfcc4f90e0bc9f494272e1331534e))
* **install:** fetch + extract Typst Universe packages to cache ([380dec0](https://github.com/cacack/ferrocv/commit/380dec0c667e30d380aac474c5631df8b0119824))
* **install:** scenario coverage with a local fixture HTTP server ([1b0f7ae](https://github.com/cacack/ferrocv/commit/1b0f7aebd4583b31eee09dc350ead4ca79ed2e2f))
* **install:** wire themes install CLI to recursive resolver ([b3df62e](https://github.com/cacack/ferrocv/commit/b3df62e6a6b3d7a08a5f882a4d705eec49c114cc))
* **themes:** add basic-resume theme adapter ([b52332c](https://github.com/cacack/ferrocv/commit/b52332c557036068b831a7759bfdcbe8dd69112f)), closes [#37](https://github.com/cacack/ferrocv/issues/37)
* **themes:** add native html-minimal theme source ([8a4e1a7](https://github.com/cacack/ferrocv/commit/8a4e1a72f658bf0d16a39373df39628212553747)), closes [#64](https://github.com/cacack/ferrocv/issues/64)
* **themes:** assert html-minimal semantic-HTML default via tests ([d2d5a57](https://github.com/cacack/ferrocv/commit/d2d5a57a02cbcceb6408f4dfd131418561d6b51f))
* **themes:** register html-minimal in theme registry ([6da0af6](https://github.com/cacack/ferrocv/commit/6da0af67f73621c0c5dd27aa7e7395580b024cef)), closes [#64](https://github.com/cacack/ferrocv/issues/64)
* **themes:** resolve --theme from local filesystem paths ([056de47](https://github.com/cacack/ferrocv/commit/056de470ea77f5f436fe7f17ee351b3d122a33ca))
* **themes:** resolve @preview/... specs from local installer cache ([7dda1fe](https://github.com/cacack/ferrocv/commit/7dda1fef55f7880c70a1bb6e4eb293d6082cd449))


### Bug Fixes

* **test:** use Path::ends_with for cross-platform cache-miss assertion ([96260cd](https://github.com/cacack/ferrocv/commit/96260cd5820a3fbbbea260501f5eb4a98057f406))

## [0.5.0](https://github.com/cacack/ferrocv/compare/v0.4.0...v0.5.0) (2026-04-20)


### Features

* **action:** add setup-ferrocv composite action ([ed6abe9](https://github.com/cacack/ferrocv/commit/ed6abe9f77dd52f84c9deee385a80bc89ba84cec))
* **cli:** default --theme to text-minimal for pdf rendering ([d41f517](https://github.com/cacack/ferrocv/commit/d41f51779e99a59a8fc50e8bfda918cdc57490b7)), closes [#52](https://github.com/cacack/ferrocv/issues/52)


### Bug Fixes

* **action:** prefer shasum when sha256sum is missing (macOS) ([10ec6a7](https://github.com/cacack/ferrocv/commit/10ec6a7f915de52f7b5e1fdd9787bf078065b0cf))
* **action:** use target-named sha256 sidecar filename ([2ced855](https://github.com/cacack/ferrocv/commit/2ced855a270fde93c53404dc5e76c56819516311))

## [0.4.0](https://github.com/cacack/ferrocv/compare/v0.3.0...v0.4.0) (2026-04-20)


### Features

* **cli:** add `themes list` subcommand ([89a29ab](https://github.com/cacack/ferrocv/commit/89a29ab4b76bc71e58da2628d028c5f308a386d6))


### Bug Fixes

* **cli:** exit 2 on `themes list` stdout write failure ([732c595](https://github.com/cacack/ferrocv/commit/732c595bece6d0dd52e2568b948f370237db6cf7))

## [0.3.0](https://github.com/cacack/ferrocv/compare/v0.2.1...v0.3.0) (2026-04-19)


### Features

* **render:** add HTML output via --format html ([5b795a5](https://github.com/cacack/ferrocv/commit/5b795a55f0c61a7061c24b60d8ea789fce76d9ea))
* **render:** add plain text output via --format text ([2321e20](https://github.com/cacack/ferrocv/commit/2321e20bb77d4b4b6059e811df2b8f869f91e431))
* **themes:** add fantastic-cv theme adapter ([6b2ba42](https://github.com/cacack/ferrocv/commit/6b2ba4206ea38cf0eb553bac3ff7fb3cb211c438))
* **themes:** add modern-cv theme adapter ([f654abd](https://github.com/cacack/ferrocv/commit/f654abdf4b8dc92c3190693b7b966d9af71abb75))


### Bug Fixes

* **themes/fantastic-cv:** guard link() against empty URLs ([1efcf1b](https://github.com/cacack/ferrocv/commit/1efcf1b1135e37349be59921c54aea6eb5b452eb))
* **themes/text-minimal:** render all standard JSON Resume sections ([85d8f2f](https://github.com/cacack/ferrocv/commit/85d8f2f71a08119448023be5d1d19daaf4b7ac85))

## [0.2.1](https://github.com/cacack/ferrocv/compare/v0.2.0...v0.2.1) (2026-04-19)


### Bug Fixes

* **cli:** add summary header to validation error output ([9fd5d6e](https://github.com/cacack/ferrocv/commit/9fd5d6eab659c9ff8b2eafe97171b1dc538538a4))
* **theme:** accept schema-valid-but-sparse resumes in typst-jsonresume-cv ([978081f](https://github.com/cacack/ferrocv/commit/978081f498d0d574c04c5635d2da4d2a7d4ef80d))

## [0.2.0](https://github.com/cacack/ferrocv/compare/v0.1.0...v0.2.0) (2026-04-19)


### Features

* **render:** add render subcommand with typst-jsonresume-cv theme ([3882d2a](https://github.com/cacack/ferrocv/commit/3882d2a9bbe37a7ff32fa51f5bad4980914fb11b)), closes [#12](https://github.com/cacack/ferrocv/issues/12) [#13](https://github.com/cacack/ferrocv/issues/13)
* **render:** embed Typst crate for in-process PDF compilation ([c09c12c](https://github.com/cacack/ferrocv/commit/c09c12c32918a97cfa652a88fe2f4c32ede2983e))


### Bug Fixes

* **test:** normalize golden line endings for Windows CI ([d7a01cc](https://github.com/cacack/ferrocv/commit/d7a01cc769270c43f4947efae0053e6f8d7be586))

## 0.1.0 (2026-04-18)


### Features

* add ferrocv validate subcommand ([693907a](https://github.com/cacack/ferrocv/commit/693907ae170e13479155197cebee0c5d8664c30e)), closes [#10](https://github.com/cacack/ferrocv/issues/10)
* bundle JSON Resume v1.0.0 schema in the binary ([0421e93](https://github.com/cacack/ferrocv/commit/0421e93cd6615408116b7970ed7b1b6d79dcebe4)), closes [#9](https://github.com/cacack/ferrocv/issues/9)
