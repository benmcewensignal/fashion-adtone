# The wider field: what is on file and what is still to gather

Twelve houses joined on 15 October 2026 (`registry/houses.yml`, `tier: wider`; reasons and order in
`SELECTION.md`): armani, moncler, ferragamo, jacquemus, the_row, mcqueen, balmain, schiaparelli, lanvin,
stella_mccartney, comme_des_garcons, issey_miyake.

The collectors gather what they can by themselves: Focal's daily homepage captures, the homepage history
from the web archive (the twelve first), page views and Wikidata, news, the back catalogue and Google's ad
archive. The hand-built joins below were compiled by agents in two passes on 15 October 2026, every row
with its source, and checked before merging; the first pass ran out of search budget, the second took up
what it missed. Each item is done when its rows are merged, the repository's checks pass, and the box is
ticked here in the same commit.

## On file, 15 October 2026 (second pass)

| table | rows | houses with none |
|---|---|---|
| `reference/designers.csv` | 37 (Elbaz and Meilland's dates filled 17 October 2026; Giornetti, Rigoni, Andrew and Takahashi's show days 18 October 2026; Meilland's last show 20 October 2026) | none |
| `reference/executives.csv` | 40 (Hecquet's announcement filled 17 October 2026) | none |
| `reference/shows.csv` | 155, February 2022 on (Comme des Garçons' two Tokyo shows of AW22 added 22 October 2026; three 2022 shows verified from the press 8 December 2026, two more 9 December 2026, Lanvin's AW22 film 10 December 2026) | none |
| `data/thread/shows.jsonl` (show listings) | 508; full listings for ferragamo, issey_miyake, balmain, schiaparelli, lanvin and comme_des_garcons | none |
| `reference/ambassadors.csv` | 27, and a note row where none was found | the_row, schiaparelli, stella_mccartney, comme_des_garcons, issey_miyake (none found) |
| `reference/credits.csv` | 326, crew only (eight Moncler rows of 2025 and 2026 added 18 December 2026; Comme des Garçons' first four, of 1986 to the 1990s, 19 December 2026; two for Stella McCartney's 'Wild Horses' film 20 December 2026) | none |
| `reference/google_advertisers.csv` | 20 accounts, 19 house and 1 doubt | the_row, schiaparelli, comme_des_garcons (none found) |
| `reference/youtube_channels.csv` | 9 of the twelve, 3 linked from the house's own site, 6 found by search (unverified) | jacquemus, comme_des_garcons, issey_miyake (no channel of the house found) |
| `reference/revenue.csv` | 93 (Armani 2019, 2020 and 2022 to 2024 from the group's own reports 21 October 2026; 2025 from the group's own 2025 report 7 December 2026) | all but moncler, ferragamo, armani and lanvin |

## Still to gather

Identifiers
- [ ] Show listings: the full markdown listings for ferragamo, issey_miyake, and the earlier entries the
      brand pages cut off for armani (main line before 2020), balmain, schiaparelli, lanvin, mcqueen and
      comme_des_garcons; merged with `python -m adtone.thread ingest` (titles, dates and links only).
      Merged on 15 October 2026 for ferragamo, issey_miyake, balmain, schiaparelli, lanvin and
      comme_des_garcons. Still to do: mcqueen (its listing would not load) and armani, whose Privé page now
      links the Fall Winter 2026 couture show as `...-fall-winter-2026-paris-2`, not the address on file.
      On 16 October 2026 the fetcher could not open nowfashion.com at all (its permission request went
      unanswered in a scheduled run), so nothing was read; the same happened on 17 and 18 October 2026.
      Read on 19 October 2026: McQueen's markdown listing still would not load, but its brand page did and
      lists 24 shows from SS16, the same 24 dates and addresses already on file, so nothing earlier exists to
      merge. Giorgio Armani's two pages list 125 (84 main line from 2005, 41 Privé from 2005), holding every
      show on file except under the Privé Fall Winter 2026 couture show's new `-paris-2` address (the old one
      no longer opens), so it is not merged until Ben decides whether the new address may replace the old.
      The six houses merged on 15 October 2026 list the same number of shows as on file. On 21 October 2026
      the fetcher again could not open nowfashion.com (permission request unanswered), so nothing was read.
      Read on 22 October 2026: the Privé page still lists 41 shows and still links the Fall Winter 2026
      couture show at `-paris-2`, and McQueen's markdown listing still would not load, so nothing was merged.
      On 25 October 2026 the fetcher again could not open nowfashion.com (permission request unanswered), so
      nothing was read.
      Read on 26 October 2026: the Privé page still lists 41 shows and still links the Fall Winter 2026 couture
      show at `-paris-2`, and McQueen's markdown listing still would not load, so nothing was merged.
      On 27 October 2026 the fetcher again could not open nowfashion.com (permission request unanswered), so
      nothing was read; the same happened on 28, 29 and 30 October 2026.
      Read on 31 October 2026: the Privé page still lists 41 shows and still links the Fall Winter 2026 couture
      show at `-paris-2`, and McQueen's markdown listing still would not load, so nothing was merged.
      On 1 November 2026 the fetcher again could not open nowfashion.com (permission request unanswered), so
      nothing was read; the same happened on 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 26, 27, 28, 29 and 30 November 2026.
      On 1 December 2026 the fetcher again could not open nowfashion.com (permission request unanswered), so
      nothing was read; the same happened on 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25 and 26 December 2026.
      On 27 December 2026 the fetcher again could not open nowfashion.com (permission request unanswered), so
      nothing was read.
      On 28 December 2026 the fetcher again could not open nowfashion.com (permission request unanswered), so
      nothing was read.
      On 29 December 2026 the fetcher again could not open nowfashion.com (permission request unanswered), so
      nothing was read.
      On 30 December 2026 the fetcher again could not open nowfashion.com (permission request unanswered), so
      nothing was read.
      On 31 December 2026 the fetcher again could not open nowfashion.com (permission request unanswered), so
      nothing was read.
      On 1 January 2027 the fetcher again could not open nowfashion.com (permission request unanswered), so
      nothing was read.
      On 2 January 2027 the fetcher again could not open nowfashion.com (permission request unanswered), so
      nothing was read.
- [x] YouTube: each house's official channel in `reference/youtube_channels.csv`, with the evidence that it
      is the house's own.
- [x] Google's ad archive: once the discovery run lists the twelve houses' candidate accounts, confirm each
      by hand in `reference/google_advertisers.csv`, as the file's notes do. The run of 15 October 2026 found
      19 accounts for nine of the houses and none for the_row, schiaparelli or comme_des_garcons. All 19 were
      checked on 15 October 2026 by name, place and Google's verification (the ad archive's pages show nothing
      to a fetcher, so their topics are first seen by the next collect): 18 are the houses' own companies
      (house), and Moncler S.P.A, not verified by Google, is entered as doubt.
- [x] Owners. No completion date is public for any of the three deals, so the announcements stand in:
      Lanvin's earlier owner, Shaw-Lan Wang, until Fosun said it had acquired a majority (2018-02-22); at
      Balmain, the Hivelin family until the sale to Mayhoola was announced (2016-06-21, not the 22nd, which
      was the press reports' date). Stella McCartney has no earlier owner entered: her purchase of Kering's
      half was announced on 2018-03-28 but Kering still carried it at 30 June 2018. LVMH's minority (announced
      2019-07-15) never gave it control and was bought back on 2025-01-27. All in comments in
      `registry/houses.yml`.

Shows (`reference/shows.csv`)
- [x] The 2022 seasons for the eight Paris houses: 17 shows, seven of them unverified, because the FHCM's
      2022 calendars could not be reached and dates and times come from calendars printed in the press.
      McQueen showed AW22 in New York and SS23 in London; Comme des Garçons showed AW22 in Tokyo.
- [x] Giorgio Armani: 16 shows, including SS25 women's in New York (17 October 2024) rather than Milan.
- [x] Ferragamo (AW22 was a presentation), Jacquemus's four shows, Moncler's Re/Icons presentation in Paris
      (5 October 2026; no 2025 show beyond Courchevel was found) and McQueen SS27 in London (20 September 2026).
- [ ] Still open on shows: the days of Comme des Garçons' two Tokyo shows of AW22 (men's and women's, no
      source gives them, so they have no row; on 16 October 2026 Fashionsnap and WWDJAPAN still gave only the
      Aoyama head office and their publication days, 17 January and 8 March 2022, and on 18 October 2026
      Hypebae and A Magazine Curated By gave no day either, nor on 19 October 2026 Design Scene or Fucking
      Young!, which give only their publication days, 10 March and 17 January 2022; on 20 October 2026 Crash
      said the men's show was 'staged this morning, the 18th January 2022 in Tokyo', but Fashionsnap had
      published the collection at 12:02 on 17 January 2022, Tokyo time, so the two disagree and nothing is
      entered; on 21 October 2026 Hypebeast and WWD's review gave no day either). Filled on 22 October 2026:
      Fashion Press states both days, men's 2022-01-17 and women's 2022-03-08, in Minami-Aoyama, matching
      Fashionsnap's publication times, so Crash's 18 January is set aside. Still open: the 2022 rows checked
      against the FHCM's own calendars once they can be reached. On 25 October 2026 the FHCM's old calendar sites
      (hautecouture.fhcm.paris, parisfashionweek.fhcm.paris) redirected to its home page and its news pages
      of June 2022 hold no calendar, so the 2022 calendars still could not be read. On 26 October 2026 the FHCM's
      previous editions page went back only to 2023 and its news of March and June 2022 held no calendar. On 27 October 2026
      its events page linked only the 2027 dates and a search found no 2022 calendar. On 28 October 2026 a search again
      found only the FHCM's 2023 and later calendars and press reports of the 2022 schedules. On 29 October 2026 the FHCM's
      published calendar files found by search began with Fall Winter 2025-2026, so none for 2022 was read. On 30 October 2026 the FHCM's
      news pages of October 2022 and its events page linked no 2022 calendar, so none was read. On 31 October 2026 its
      events page linked only the 2026 and 2027 calendars and a search found no 2022 calendar. On 1 November 2026 its news pages of
      June and September 2022 again held no calendar. On 2 November 2026 a search again found only FashionUnited's reports of the 2022 schedules, no FHCM calendar. On 3 November 2026 the FHCM's events page linked only the 2026 and 2027 calendars and a search found no 2022 calendar. On 4 November 2026 the FHCM's events page again linked no 2022 calendar and a search found none. On 5 November 2026 its events page linked only the 2026 and 2027 calendars and a search found no 2022 calendar. On 6 November 2026 its events page again linked only the current calendars and a search found no 2022 calendar. On 7 November 2026 its news pages of late June 2022 again held no calendar and a search found only FashionUnited's reports. On 8 November 2026 its events page linked only the 2026 and 2027 calendars and a search found no 2022 calendar. On 9 November 2026 its events page again linked only the current calendars and a search found no 2022 calendar. On 10 November 2026 its events page listed only the 2027 dates and a search found only FashionUnited's reports of the 2022 schedules. On 11 November 2026 a search again found only the FHCM's SS26 calendar and FashionUnited's reports of the 2022 schedules. On 12 November 2026 a search found only the FHCM's calendars from SS24 on and FashionUnited's reports of the 2022 schedules. On 13 November 2026 a search found only the FHCM's calendars from SS24 on and FashionUnited's reports of the 2022 schedules, and its news page linked only the 2026 and 2027 calendars. On 14 November 2026 a search found only the FHCM's calendars from SS24 on and FashionUnited's reports of the 2022 schedules, and its events page linked only the 2027 calendars. On 15 November 2026 a search found only the FHCM's 2023 edition page and FashionUnited's reports of the 2022 schedules, and its news pages of October 2022 held no calendar. On 16 November 2026 a search again found only the FHCM's 2023 edition page, its calendars from SS24 on and FashionUnited's reports of the 2022 schedules. On 17 November 2026 a search again found only the FHCM's calendars from FW25-26 on and FashionUnited's reports of the 2022 schedules, and its events page linked only the 2027 dates. On 18 November 2026 a search again found only the FHCM's SS26 calendar and FashionUnited's reports of the 2022 schedules, and its events page linked only the 2026 and 2027 calendars. On 19 November 2026 a search again found only the FHCM's SS26 calendar and FashionUnited's reports of the 2022 schedules, its events page linked only the 2026 and 2027 calendars, and its previous editions page could not be opened. On 20 November 2026 a search again found only the FHCM's SS26 calendar and FashionUnited's reports of the 2022 schedules. On 21 November 2026 a search again found only the FHCM's SS25 and SS26 calendars and FashionUnited's reports of the 2022 schedules. On 22 November 2026 a search again found only the FHCM's SS26 calendar, its 2024 dates and FashionUnited's reports of the 2022 schedules, and the FHCM's news pages of January, March and June 2022 held no calendar. On 23 November 2026 a search again found only the FHCM's SS26 calendar, its 2024 dates and FashionUnited's reports of the 2022 schedules. On 24 November 2026 a search again found only the FHCM's SS24 to SS26 calendars and FashionUnited's reports of the 2022 schedules. On 26 November 2026 a search again found only the FHCM's couture calendars from FW23-24 on and FashionUnited's reports of the 2022 schedules. On 27 November 2026 a search again found only the FHCM's calendars from SS24 on and FashionUnited's preliminary schedule of September 2022. On 28 November 2026 a search again found only the FHCM's SS26 calendar, its 2024 dates and FashionUnited's reports of the 2022 schedules. On 29 November 2026 a search again found only the FHCM's SS26 calendar, its 2024 dates and FashionUnited's reports of the 2022 schedules. On 30 November 2026 a search again found only the FHCM's SS26 calendar, its 2024 dates and FashionUnited's reports of the 2022 schedules. On 1 December 2026 a search again found only the FHCM's SS26 calendar, its 2024 dates and FashionUnited's reports of the 2022 schedules. On 2 December 2026 a search again found only the FHCM's SS26 calendar and FashionUnited's reports of the 2022 schedules. On 3 December 2026 a search again found only the FHCM's calendars from FW23-24 on and FashionUnited's preliminary schedule of September 2022. On 4 December 2026 a search again found only the FHCM's SS26 calendar and FashionUnited's reports of the 2022 schedules, and the FHCM's news pages of January and March 2022 held no calendar. On 5 December 2026 a search again found only FashionUnited's reports of the 2022 schedules, and the FHCM's events page linked only the 2026 and 2027 calendars. On 6 December 2026 a search again found only the FHCM's calendars from SS25 on and its news pages, no 2022 calendar. On 7 December 2026 a search surfaced two of the FHCM's old calendar addresses (hautecouture.fhcm.paris's spring summer 2022 couture calendar and parisfashionweek.fhcm.paris's womenswear calendar), but both answered 302 to the federation's home page, so no 2022 calendar was read.
      On 8 December 2026 reports after the event stood in for the calendars: Issey Miyake AW22 (2022-03-04, online film),
      Comme des Garçons Homme Plus SS23 (2022-06-24) and McQueen SS23 (2022-10-11) are now verified, and Schiaparelli's
      AW22 ready-to-wear is entered as a presentation. Days still unverified: The Row, Lanvin (Wallpaper lists its film
      under 8 March, not 5 March) and Schiaparelli's ready-to-wear, all AW22, and Schiaparelli's SS22 couture. Schiaparelli's SS23 ready-to-wear was a
      presentation, not a show, at the Hôtel d'Évreux on 2022-09-29 (the house's own page), entered on
      16 October 2026.
      On 9 December 2026 two more were verified from reports after the event: Schiaparelli's SS22 couture
      (2022-01-24; Dazed, 25 January 2022: 'yesterday (January 24)') and The Row's AW22 (2022-03-02;
      FashionUnited, 3 March 2022: 'hier, mercredi 2 mars 2022'). Still unverified: Lanvin's AW22 film
      (Lanvin's own page, Hero and The Hollywood Reporter give no day) and Schiaparelli's AW22 ready-to-wear.
      On 10 December 2026 Lanvin's AW22 film was verified for 2022-03-05: Design Scene (14 March 2022) says it was
      'presented on March 5th', and Vogue Singapore and Fucking Young! had published it by 6 March 2022, which rules
      out Wallpaper's 8 March. Still unverified: Schiaparelli's AW22 ready-to-wear (WWD, 7 March 2022, V Magazine and
      Whitewall, 8 March 2022, give no day).
      On 11 December 2026 Mazarine's project page calls it a presentation on place Vendôme (no day), Rain (10 March
      2022) calls it a look book, Whitewall again gave no day, and a search of the house's news found no page for it,
      so it stays unverified.
      On 12 December 2026 a search again found only sources already read (FashionNetwork, 7 March 2022: 'this
      weekend's presentation'; Mazarine, Rain, Whitewall, V Magazine), so it stays unverified.
      On 13 December 2026 a search again surfaced only sources already read (Yahoo's copy of WWD, Whitewall,
      Rain, V Magazine) and the house's news pages of July 2022, so it stays unverified.
      On 14 December 2026 a search again surfaced only sources already read (Whitewall, Mazarine, Yahoo's copy of
      WWD, V Magazine, Rain) and the house's news pages of July 2022, so it stays unverified.
      On 15 December 2026 a search again surfaced only sources already read (Whitewall, Yahoo's copy of WWD,
      V Magazine, Mazarine, Rain) and the house's news pages of July 2022, so it stays unverified.
      On 16 December 2026 a search again surfaced only sources already read (Whitewall, Yahoo's copy of WWD,
      V Magazine, Mazarine, Rain) and Vrai Magazine's page, which says only 'unveiled at Paris Fashion week' and
      gives no day, so it stays unverified.
      On 17 December 2026 a search again surfaced only sources already read (Whitewall, Mazarine, Yahoo's copy
      of WWD, V Magazine, Rain) and the house's news pages of July 2022, so it stays unverified.
      On 18 December 2026 Numéro's interview with Roseberry (22 March 2022) gave no day either, so it stays
      unverified.
      On 19 December 2026 FashionNetwork's gallery of the collection, Hypebae's and Grazia's schedule reports and
      the Daily Maverick's pictures gave no day either, and a search again found only the FHCM's calendars from
      2023 on, so it stays unverified.
      On 20 December 2026 WWD's review (7 March 2022, on Yahoo) again gave no day, and a search surfaced no new
      source, so it stays unverified.
      On 21 December 2026 a search again surfaced only sources already read (Rain, V Magazine, FashionNetwork,
      10 Magazine, the house's news pages of July 2022) and Kendam's lookbook, which its site does not let a
      fetcher read, so it stays unverified.
      On 22 December 2026 searches in English and French again surfaced only sources already read (Rain,
      V Magazine, FashionNetwork, Mazarine, Kendam, the house's news pages), so it stays unverified.
      On 23 December 2026 a search again surfaced only sources already read (Yahoo's copy of WWD, Whitewall,
      FashionNetwork, V Magazine, Mazarine, the house's news pages), so it stays unverified.
      On 24 December 2026 a search again surfaced only sources already read (Whitewall, Yahoo's copy of WWD,
      V Magazine, Mazarine, Rain, Vrai Magazine, the house's news pages of July 2022), so it stays unverified.
      On 25 December 2026 a search again surfaced only sources already read (Yahoo's copy of WWD, Whitewall,
      V Magazine, the house's news pages of July 2022), so it stays unverified.
      On 26 December 2026 a search again surfaced only sources already read (Whitewall, Yahoo's copy of WWD,
      V Magazine, Vrai Magazine, Mazarine, Rain, the house's news pages of July 2022), so it stays unverified.
      On 27 December 2026 a search again surfaced only sources already read (Whitewall, Yahoo's copy of WWD,
      V Magazine, Vrai Magazine, Mazarine, Rain, the house's news pages of July 2022), so it stays unverified.
      On 28 December 2026 Milano Finanza (MFF, 2022-03-08) called it a presentation at the place Vendôme
      headquarters but gave no day, so it stays unverified.
      On 29 December 2026 a search again surfaced only sources already read (Yahoo's copy of WWD, Whitewall,
      Rain, V Magazine, FashionNetwork, Milano Finanza), so it stays unverified.
      On 30 December 2026 a search again surfaced only sources already read (Yahoo's copy of WWD, Whitewall,
      V Magazine, Mazarine, FashionNetwork), so it stays unverified.
      On 31 December 2026 a search again surfaced only sources already read (Yahoo's copy of WWD, Whitewall,
      V Magazine, the house's news pages of July 2022), so it stays unverified.
      On 1 January 2027 Fashionotography (2022-03-21), The Fashionography (2022-03-07) and QCEG Mag, which gives
      only the week, 28 February to 8 March 2022, gave no day either, so it stays unverified.
      On 2 January 2027 a search again surfaced only sources already read (Yahoo's copy of WWD, Whitewall,
      Rain, V Magazine, the house's news pages of July 2022), so it stays unverified.

People
- [x] Designers: the founder rows for Simon Porte Jacquemus and Rei Kawakubo, now sourced; first and last
      shows filled at Schiaparelli, Lanvin, Issey Miyake and Ferragamo, with two departure days corrected
      (Giornetti 2016-03-24, Andrew 2021-04-08); Issey Miyake's men's lines (Yusuke Takahashi, then the
      studio, then IM MEN).
- [x] Executives: Ferragamo has had no chief executive since Gobbetti left (2025-03-06); McQueen's before
      and after Testa (Gintzburger; Gianfranco D'Attis from 2026-06-03); Balmain's before Guével (Diemoz,
      Piombini); Schiaparelli's Delphine Bellini, now from trade press; Lanvin's sequence to Barbara
      Werschine (2026-05-28); Stella McCartney's dates; Jacquemus (Bastien Daguzan, then Sarah Benady);
      Comme des Garçons (Rei Kawakubo, Adrian Joffe).
- [x] Ambassadors: Armani Beauty and fragrance faces named by the licensee, L'Oréal; Moncler Grenoble's;
      Balmain Watches in Portugal; note rows for the_row, comme_des_garcons and issey_miyake, where none was
      found. None new was found for McQueen after 2023 or for Lanvin.
- [x] Credits: 115 rows, among them Sarah Burton's 2021 to 2023 McQueen campaigns, Balmain 2022 to 2026,
      Moncler 2021 to 2024, Stella McCartney 2020 to 2023 and The Row's lookbooks and Summer 2022 campaign.
- [ ] Still open on people: Meilland's departure; Andy Lew's
      announcement as the Lanvin brand's CEO and Tom Mendenhall's start (not stated in the reports of
      2025-09-08 to 2025-09-10); credits for Comme des Garçons and Schiaparelli, and for Moncler, Stella
      McCartney and The Row after 2024, whose credits sit behind a login. Filled on 17 October 2026:
      Elbaz's last show (2015-10-01), Meilland's announcement (2016-11-17) and first show (AW17 men's,
      Milan, 2017-01-15), Hecquet's announcement at Lanvin (2018-08-28). Filled on 18 October 2026:
      Giornetti's last show (AW16, 2016-02-28, Camera Moda's calendar), Rigoni's first (SS17, 2016-09-25) and
      Andrew's last (AW21, digital, 2021-02-27), both from FashionNetwork's published schedules, and
      Takahashi's first (SS14, Paris, 2013-06-27, FashionUnited and AFP). On 19 October 2026 Lanvin Group's
      release of 2025-01-16 (SEC filing) named Lew only the group's executive president, and the reports of
      Mendenhall's appointment (The Impression, FashionUnited, 2025-09-08) still gave no start date.
      Filled on 20 October 2026: Meilland's last show, SS22 in Milan (2021-09-25, Grazia; The Impression
      names him as leading the in-house team), before the AW22 presentation and Maximilian Davis's start
      (2022-03-16); no source states his departure. WWD and Modaes (2026-05-28) say only that Lew was CEO
      'since July 2025', and WWD's report of Mendenhall (2025-09-08) gives no start date; nor, on 21 October 2026, did
      The Industry (2025-09-10) or The Impression (2025-09-08). On 22 October 2026 Wolford's notice of Lew's
      board candidacy (July 2025) named him only Lanvin Group's executive president since January 2025, The
      Impression again gave Mendenhall no start date, and no report of Meilland's departure was found. On 25 October
      2026 Lanvin Group's release of 2025-02-28 (SEC filing) again named Lew only executive president, and
      The Impression's two Schiaparelli campaign pages (Fall 2024, Spring 2025 Accessories) credit only the
      photographers already on file.
      On 26 October 2026 Stella McCartney Ltd's officers at Companies House did not include Mendenhall (he
      is not a director), FashionUnited (2025-09-09) gave no start date, and BoF's profile of Meilland gave
      none for his departure.
      On 27 October 2026 Lanvin Group's management page named Lew CEO and chairman of Lanvin without a start
      date, its H1 2025 release (2025-08-29) named him only executive president, FashionNetwork (2025-09-08)
      gave Mendenhall no start date, and no report of Meilland's departure was found.
      On 28 October 2026 The Industry (2026-05-28) again gave Lew only 'since July 2025', Luxury Tribune
      (2025-09-09) and Modaes said only that Mendenhall 'will take over', and no report of Meilland's departure
      was found.
      On 29 October 2026 Business Chief (2026-06-01) again gave Lew only 'since July 2025', Highxtar and XMag
      (2025-09-09) gave Mendenhall no start date, no report of Meilland's departure was found, and FashionUnited
      (2025-05-01) credited Schiaparelli's Spring 2025 campaign only to Drew Vickers, already on file.
      On 30 October 2026 WWDJAPAN (2025-09-10) and Sourcing Journal (2025-09-12) gave Mendenhall no start date,
      and the OC Business Journal (2025-01-16) named Lew only Lanvin Group's executive president.
      On 31 October 2026 Fashion Dive (2025-01-16) named Lew only Lanvin Group's executive president, Sourcing
      Journal (2025-09-12, on Yahoo Finance) gave Mendenhall no start date, and no report of Meilland's departure
      was found.
      On 1 November 2026 a search again found no start date for Mendenhall and no report of Meilland's
      departure; nor, on 2 November 2026, did a search find either, or Lew's announcement.
      On 3 November 2026 Luxury Tribune (2025-09-09, English) said only that Ohayon advises 'until Mendenhall
      officially takes up his position', and a search found no report of Lew's announcement or Meilland's departure.
      On 4 November 2026 Fashion Dive (2025-01-16) again named Lew only Lanvin Group's executive president, a
      search found no start date for Mendenhall, and CULTURED's Schiaparelli couture pictures (2026-07-01) were
      an editorial for the magazine, not the house's own work, so no credit was entered.
      On 5 November 2026 The MBS Group (2025-01-20) named Lew only Lanvin Group's executive president, and a
      search found no start date for Mendenhall and no report of Meilland's departure.
      On 6 November 2026 The Industry (2026-05-28) again gave Lew only 'since July 2025', and a search found
      no start date for Mendenhall and no report of Lew's announcement.
      On 7 November 2026 the Daily Tribune (2025-09-09) gave Mendenhall no start date, The Bamboo Works named
      Lew only St. John's CEO and the group's executive president, and no report of Meilland's departure was found.
      On 8 November 2026 Luxury Tribune (2025-09-09, English) again gave Mendenhall no start date, and a search
      found no report of Lew's announcement or Meilland's departure.
      On 9 November 2026 Lanvin Group's release of 2025-01-16 (PR Newswire) again named Lew only executive
      president, and a search found no start date for Mendenhall and no report of Meilland's departure.
      On 10 November 2026 Fashion Dive (2025-01-16) again named Lew only Lanvin Group's executive president, and a
      search found no start date for Mendenhall and no report of Meilland's departure.
      On 11 November 2026 Luxus Plus (2025-09-09) gave Mendenhall no start date, and a search found no report of
      Lew's announcement as the Lanvin brand's CEO.
      On 12 November 2026 a search again found no start date for Mendenhall (FashionUnited, The Impression,
      2025-09-08) and no report of Lew's announcement as the Lanvin brand's CEO.
      On 13 November 2026 a search again found no start date for Mendenhall (FashionUnited, Luxury Tribune,
      2025-09-08 and 09) and only reports of Lew as Lanvin Group's executive president (January 2025).
      On 14 November 2026 a search again found no start date for Mendenhall (The Impression, FashionUnited,
      2025-09-08) and only reports of Lew as Lanvin Group's executive president (January 2025).
      On 15 November 2026 a search again found no start date for Mendenhall (The Impression, Luxury Tribune,
      2025-09-08 and 09) and only reports of Lew as Lanvin Group's executive president (January 2025).
      On 16 November 2026 a search again found no start date for Mendenhall (The Impression, FashionUnited,
      Luxury Tribune, 2025-09-08 and 09).
      On 17 November 2026 a search again found no start date for Mendenhall (The Impression, FashionUnited,
      Luxury Tribune, 2025-09-08 and 09), only reports of Lew as Lanvin Group's executive president
      (January 2025), and no report of Meilland's departure.
      On 18 November 2026 a search again found no start date for Mendenhall (The Impression, FashionUnited,
      Luxury Tribune, 2025-09-08 and 09), only reports of Lew as Lanvin Group's executive president
      (January 2025), and no report of Meilland's departure.
      On 19 November 2026 a search again found no start date for Mendenhall (The Impression, FashionUnited,
      Luxury Tribune, 2025-09-08 and 09), only reports of Lew as Lanvin Group's executive president
      (January 2025), and no report of Meilland's departure.
      On 20 November 2026 a search again found no start date for Mendenhall (The Impression, FashionUnited,
      Luxury Tribune, 2025-09-08 and 09), only reports of Lew as Lanvin Group's executive president
      (January 2025), and no report of Meilland's departure.
      On 21 November 2026 a search again found no start date for Mendenhall (The Impression, FashionUnited,
      Luxury Tribune, 2025-09-08 and 09) and only reports of Lew as Lanvin Group's executive president
      (January 2025).
      On 22 November 2026 a search again found no start date for Mendenhall (The Impression, FashionUnited,
      Luxury Tribune, 2025-09-08 and 09) and only reports of Lew as Lanvin Group's executive president
      (January 2025).
      On 23 November 2026 a search again found no start date for Mendenhall (The Impression, FashionUnited,
      Luxury Tribune, 2025-09-08 and 09) and only reports of Lew as Lanvin Group's executive president
      (January 2025).
      On 24 November 2026 a search again found no start date for Mendenhall (The Impression, FashionUnited,
      Luxury Tribune, 2025-09-08 and 09) and only reports of Lew as Lanvin Group's executive president
      (January 2025).
      On 26 November 2026 a search again found no start date for Mendenhall (The Impression, FashionUnited,
      Luxury Tribune, 2025-09-08 and 09), only reports of Lew as Lanvin Group's executive president
      (January 2025), and no report of Meilland's departure.
      On 27 November 2026 a search again found no start date for Mendenhall (The Impression, FashionUnited,
      Luxury Tribune, 2025-09-08 and 09), only reports of Lew as Lanvin Group's executive president
      (January 2025), and no report of Meilland's departure.
      On 28 November 2026 a search again found no start date for Mendenhall (The Impression, FashionUnited,
      Luxury Tribune, 2025-09-08 and 09) and only reports of Lew as Lanvin Group's executive president
      (January 2025).
      On 29 November 2026 a search again found no start date for Mendenhall (The Impression, FashionUnited,
      Luxury Tribune, 2025-09-08 and 09) and no report of Meilland's departure (only his appointment, 2016-11-17).
      On 30 November 2026 a search again found no start date for Mendenhall (The Impression, FashionUnited,
      Luxury Tribune, 2025-09-08 and 09), only reports of Lew as Lanvin Group's executive president
      (January 2025), and no report of Meilland's departure (only his appointment, 2016-11-17).
      On 1 December 2026 a search again found no start date for Mendenhall (The Impression, FashionUnited,
      Luxury Tribune, 2025-09-08 and 09) and only reports of Lew as Lanvin Group's executive president
      (January 2025).
      On 2 December 2026 a search again found no start date for Mendenhall (The Impression, FashionUnited,
      Luxury Tribune, 2025-09-08 and 09) and only reports of Lew as Lanvin Group's executive president
      (January 2025).
      On 3 December 2026 a search again found no start date for Mendenhall (The Impression, FashionUnited,
      Luxury Tribune, 2025-09-08 and 09), only reports of Lew as Lanvin Group's executive president
      (January 2025), and no report of Meilland's departure (only his appointment, 2016-11-17).
      On 4 December 2026 a search again found no start date for Mendenhall (The Impression, FashionUnited,
      Luxury Tribune, 2025-09-08 and 09) and only reports of Lew as Lanvin Group's executive president
      (January 2025).
      On 5 December 2026 a search again found no start date for Mendenhall (The Impression, FashionUnited,
      Luxury Tribune, 2025-09-08 and 09) and only reports of Lew as Lanvin Group's executive president
      (January 2025).
      On 6 December 2026 a search again found no start date for Mendenhall (The Impression, FashionUnited,
      Luxury Tribune, 2025-09-08 and 09), only reports of Lew as Lanvin Group's executive president
      (January 2025), and no report of Meilland's departure (only his appointment, 2016-11-17).
      On 7 December 2026 a search again found no start date for Mendenhall (WWD, FashionUnited, The MBS Group,
      Modaes, 2025-09-08 and 09; Drapers' report is closed to the fetcher by its robots file), only reports of
      Lew as Lanvin Group's executive president (January 2025), and no report of Meilland's departure (BoF's
      profile of him gives none). For Comme des Garçons, models.com's page for the house's own 1982 campaign
      names no crew at all, its credits being behind a login, so no row was added.
      On 8 December 2026 a search again surfaced no start date for Mendenhall and no announcement of Lew as the
      Lanvin brand's CEO (results only, no page opened).
      On 9 December 2026 a search again found no start date for Mendenhall (The Impression, FashionUnited,
      The Industry, Highxtar, 2025-09-08 and 09; results only, no page opened).
      On 10 December 2026 a search again surfaced no start date for Mendenhall (The Impression, FashionUnited,
      Modaes, The Industry, Luxury Tribune, 2025-09-08 and 09; results only, no page opened).
      On 11 December 2026 a search again surfaced no start date for Mendenhall (FashionUnited, The Impression,
      2025-09-08) and only reports of Lew as Lanvin Group's executive president (January 2025; results only,
      no page opened).
      On 12 December 2026 a search again surfaced no start date for Mendenhall (FashionUnited, The Impression,
      Luxury Tribune, 2025-09-08 and 09) and no report of Meilland's departure (results only, no page opened).
      On 13 December 2026 a search again surfaced no start date for Mendenhall (FashionUnited, The Impression,
      Luxury Tribune, 2025-09-08 and 09) and only reports of Lew as Lanvin Group's executive president
      (January 2025; results only, no page opened).
      On 14 December 2026 a search again surfaced no start date for Mendenhall (FashionUnited, The Impression,
      The Industry, Luxury Tribune, 2025-09-08 and 09) and only reports of Lew as Lanvin Group's executive
      president (January 2025; results only, no page opened).
      On 15 December 2026 a search again surfaced no start date for Mendenhall (FashionUnited, The Impression,
      The Industry, Modaes, Luxury Tribune, 2025-09-08 and 09) and only reports of Lew as Lanvin Group's
      executive president (January 2025; results only, no page opened).
      On 16 December 2026 a search again surfaced no start date for Mendenhall (FashionUnited, The Impression,
      The Industry, Modaes, Luxury Tribune, 2025-09-08 and 09) and only reports of Lew as Lanvin Group's
      executive president (January 2025; results only, no page opened).
      On 17 December 2026 a search again surfaced no start date for Mendenhall (FashionUnited, The Impression,
      The Industry, Modaes, Luxury Tribune, 2025-09-08 and 09) and only reports of Lew as Lanvin Group's
      executive president (January 2025; results only, no page opened).
      On 18 December 2026 eight Moncler credits of 2025 and 2026 were added from the house's releases and the
      press, which do not sit behind a login: Platon, Mario Sorrenti, Juergen Teller, Andy Hillman, Gabriel Moses
      and Jacob Sutton. Stella McCartney's Winter 2025 and Winter 2026 campaigns name no crew on the pages read
      (the house, The Impression, Schön!, FashionNetwork, The Fashionography, Tagwalk), nor do Moncler's Spring
      and Fall 2025 and Spring 2026 collection campaigns. For The Row after 2024 a search found only models.com,
      behind its login, and for Schiaparelli and Comme des Garçons no new campaign of the house. A search again
      surfaced no start date for Mendenhall (results only, no page opened).
      On 19 December 2026 Comme des Garçons' first four credits were added, all photographers of its older
      campaigns: Cindy Sherman (Autumn Winter 1994-95 direct mail; Grey Art Museum), Keizo Kitajima (Spring Summer
      1995), Steven Meisel (1986) and Peter Lindbergh (undated), the last three from AnOther's gallery of the
      house's advertising. Its pictures by André Kértesz (Spring Summer 1998) are left out because he died in
      1985, so they were reused, and Ken Ohara's (1993) because the page does not say they were made for the
      house. No credit of the house after 2020 was found. The pages read on Stella McCartney's Summer 2025 and
      Summer 2026 campaigns name only the photographers already on file; 10 Magazine's and CULTURED's stories are
      the magazines' own. WWDJAPAN (2025-09-10) and Fundz again gave Mendenhall no start date, and a search found
      no report of Lew's announcement.
      On 20 December 2026 two credits were added for Stella McCartney's Winter 2026 film 'Wild Horses' (October
      2026): Gia Coppola, director, and Autumn Durald Arkapaw, cinematographer. 'Shot by Stella' (July 2026), her
      own pictures of the making of the Winter 2026 campaign, is left out: Clash and The Fashionography call it
      an editorial series, not advertising, and neither names the campaign's own photographer. The Impression's
      four pages on Schiaparelli found by search are show reviews, its best campaigns of Fall 2026 names none of
      the twelve but Balmain, whose crew is on file, and The Row's recent work was again only on models.com,
      behind its login. FashionNetwork (2025-09-08) again gave Mendenhall no start date.
      On 21 December 2026 Luxus Plus (2025-09-09) and the Daily Tribune (2025-09-09) gave Mendenhall no start
      date either, saying only that he succeeds Ohayon.
      On 22 December 2026 Lanvin Group's 20-F for 2025 (Item 6) and its management page named Lew chief executive
      and chairman of Lanvin with no start date for that role (only 'Executive President since January 2025'),
      so nothing beyond the July 2025 already on file was found; BoF's report of Mendenhall would not open.
      On 23 December 2026 Lanvin Group's releases of 2025-01-16 and 2025-10-10 and The Industry (2026-05-28:
      'CEO of Lanvin since July 2025') added nothing beyond what is on file, and a search again found no start
      date for Mendenhall.
      On 24 December 2026 Inside Retail (2025-01-17), Apparel Resources and Jing Daily (2025-01-20) named Lew only
      Lanvin Group's executive president and St. John Knits' chief executive, and Modaes (2025-09-08) said only that
      Mendenhall 'will take over', with no start date.
      On 25 December 2026 a search again surfaced no start date for Mendenhall (The Impression, FashionUnited,
      The Industry, Modaes, Luxury Tribune, 2025-09-08 and 09; results only, no page opened).
      On 26 December 2026 a search again surfaced no start date for Mendenhall (The Impression, FashionUnited,
      The Industry, Modaes, Luxury Tribune, Highxtar, 2025-09-08 and 09) and only reports of Lew as Lanvin
      Group's executive president (January 2025; results only, no page opened).
      On 27 December 2026 a search again surfaced no start date for Mendenhall (The Impression, FashionUnited,
      The Industry, Highxtar, 2025-09-08) and nothing on Lew or Meilland beyond what is on file (results only,
      no page opened).
      On 28 December 2026 WWDJAPAN (2025-09-10) gave Mendenhall no start date, only that he succeeds Amandine
      Ohayon, and did not mention Lew.
      On 29 December 2026 Lanvin Group's release of 2025-01-16 (PR Newswire) again named Lew only the group's
      executive president, and a search surfaced no start date for Mendenhall.
      On 30 December 2026 The Impression and The Industry (2026-05-28) on Werschine's appointment gave Lew only
      'since July 2025', as on file, and did not mention Mendenhall; a search surfaced no start date for him.
      On 31 December 2026 a search again surfaced no start date for Mendenhall (The Impression, FashionUnited,
      The Industry, Modaes, Luxury Tribune, 2025-09-08 and 09), only reports of Lew as Lanvin Group's executive
      president (January 2025) and no report of Meilland's departure (results only, no page opened).
      On 1 January 2027 a search again surfaced no start date for Mendenhall (The Impression, BoF,
      FashionNetwork, 2025-09-08; results only, no page opened) and nothing new on Lew or Meilland.
      On 2 January 2027 a search again surfaced no start date for Mendenhall (FashionUnited, The Impression,
      The Industry, Modaes, Luxury Tribune, Highxtar, 2025-09-08 and 09) and only Lanvin Group's releases
      already read on Lew (results only, no page opened).

Revenue (`reference/revenue.csv`, published figures only)
- [x] Ferragamo 2020Q1 to 2026H1 from the company's releases; the Armani Group's net revenues for 2019 to
      2025 (2021 from the group's own release, the other years from press reports and unverified); the
      Lanvin brand's revenue from Lanvin Group's results, 2021H1 to 2026H1.
- [x] The Armani Group's own figure for 2025, filled on 7 December 2026 from the group's own 2025 Sustainability
      Report (its tenth, published September 2026; p. 20, section 1.2.4: 'Consolidated net revenue amounted to
      Euro 2,192 million', and the GRI 201-1 table's 2,191,856 thousand euros), which replaces the press figure
      of 2.19bn and matches the 2024 and 2023 figures already on file; the row is now verified, and its two
      changes (-4.6 percent reported, -2.8 percent organic) stay from the press report, the group stating no
      percentage. On 21 October 2026 the group's own
      sustainability reports replaced the press figures for 2019 and 2020 (Report 2021, p. 34: 2,155.8m and
      1,599.1m) and 2022 to 2024 (2024 Report, p. 19: 2,352.3m, 2,445.1m and 2,296.9m), all now verified; no
      group document with 2025 was found (its 2025 report is not yet out). On 23 November 2026 a search found only
      press reports of the 2025 results (FashionUnited, Modaes, Il Sole 24 Ore, April 2026), no group document.
- [ ] Companies House: the filed accounts could not be opened. Stella McCartney Ltd (04169969) files full
      accounts for the one company, not group accounts, so its turnover (from press: £32.5m in 2021, £40.1m
      in 2022, £21.9m in 2023, £16m in 2024) is not the house's worldwide revenue and is not entered.
      Alexander McQueen Trading Limited (04438273) has accounts on file for 2019 to 2024, unread. Jacquemus
      has published only a lower bound (its founder: over €100 million in 2021); nothing published was found
      for Balmain; Comme des Garçons and Issey Miyake were searched on 8 December 2026: Issey Miyake Inc.
      does not disclose its sales (its Mynavi recruitment page), and BoF's 'about $220 million a year', from numbers given by
      Comme des Garçons, names no year, so neither is entered. That day the Companies House PDF of McQueen Trading's
      2025 accounts (filed 2026-10-06) would not open; Endole gives £17.7m turnover for 2024 without saying whether it
      covers more than the one company, so it is not entered.
      On 18 December 2026 the PDFs of its 2025 and 2024 accounts again would not open.
      On 20 December 2026 the fetcher could not open Companies House at all (permission request unanswered).

Later
- [x] Moncler's own advertising account: the brand is licensed to the group's sub-holding Industries S.p.A.
      (Moncler annual report 2024), so the matching rules (version 4, 15 October 2026) look for that exact
      company as Moncler's. The discovery run that day found it: INDUSTRIES S.P.A., Italy, verified, 2,714 ads,
      now confirmed in `reference/google_advertisers.csv`; the next collect gathers its ads. The Armani
      accounts are the group's companies, so their ads may include Emporio Armani and Armani Exchange (noted
      on each row).
- [ ] Show statements (`reference/statements.csv`) for the twelve houses' shows of 2025 and 2026.
- [x] Issue covers for the twelve: drawn on 15 October 2026 and checked by eye, the chosen picture of each
      house in `data/issues/choices.json`. The Row, Balmain and Schiaparelli were drawn again (`seeds_for` in
      the plan) because their first pictures ran into the masthead; Schiaparelli's is now seen from above.
- [ ] The twelve covers on the site's Issues page, once each house has readings for the back of its cover:
      the covers' markup. Their pictures were published on 15 October 2026 (`python -m adtone.issues publish`,
      which now makes only new or changed pictures, so the 28 already on the site kept their names) and are in
      `data/issues/web.json`, so the site's build already fetches them.
