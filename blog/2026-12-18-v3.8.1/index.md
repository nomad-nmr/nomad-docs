---
slug: v3.8.1
title: Silent Night (v3.8.1)
authors: [tomlebl, claude]
tags: [NOMAD, night queue, batch submission, accounting, governance]
---

I have just released version 3.8.1 of NOMAD. There is no big new feature this time. Instead, there are about two dozen small improvements and bug fixes, and as the release goes out a week before Christmas, I prefer to think of them as presents. There is something for everyone: for people who submit samples, for those who run batch submissions and for lab managers who have to do the accounting. When the steering committee met at the end of October, I promised a release with quick fixes and small requested features before the end of the year. It turned into a bigger one than I planned, but it made it in time. And the biggest present goes to everybody who is happy to wait for their spectra until the morning.

<!--truncate-->

## The night queue for everybody

Until now, the Night checkbox in the submission form was there only for users with priority access. Everybody else ended up in the night queue only when their sample did not fit in the day allowance, and NOMAD moved it there automatically. **[Andrew Hall](https://github.com/AMRHall)** from the NMR facility at the University of Edinburgh asked for this to be opened up to all users (#330). The idea is simple. If you don't need the data urgently, you should be able to say so and let your sample wait for the night, which leaves the day queue for those who do.

From version 3.8.1, every user gets the Night checkbox and can tick it for any sample. NOMAD still ticks it and locks it for you once a sample goes over the day allowance. Samples tagged for the night by hand go through the same checks as the automatic ones, so they have to fit in the night allowance and in what is left of the night queue. Otherwise, the submission is refused with an error message.

Andrew also asked for the same in batch submission (#369). So far, the only way to run rack samples at night was a workaround in IconNMR. You could change the priority of an experiment in the IconNMR configuration for a particular group, and IconNMR would then treat it as a night experiment while NOMAD kept showing it as a daytime one. Now there is a Night checkbox next to the Book button, so rack samples can be booked into the night queue properly, and the rack table shows a day or night icon next to each booked sample.

## More presents

- **Copy first entry.** When you book several holders at once, one button now copies the first sample to all the other holders, including solvent, title (numbered), experiments, parameters and the night, priority and timed settings. Batch submission has had something similar for a while, and both Edinburgh and Imperial asked for it in the normal submission form (#274). The old limit of five holders per booking has gone as well.
- **Number of samples in accounting.** The costs table has a new Number of Samples column, which was suggested by Southampton (#395). You can also choose which columns are shown, and the CSV export follows your choice.
- **Archived grants** can be viewed separately with a Show Archived switch in Set Grants. Archived grants can only be deleted, not edited or archived again.
- **CSV download for batch racks.** The sample table of the active rack can be exported as a CSV file.
- **Queue reset for batch administrators.** Users with the batch admin access level can now reset the instrument queue. For them, the reset clears only the holders whose experiments are all completed. This one came as a pull request from **[@badukucuk](https://github.com/badukucuk)**, who picked it up from an issue I had marked as a good first issue. Thank you, and more of these are very welcome.
- **[NMRium](https://www.nmrium.org/)** has been upgraded to version 3.2.
- **Solvents.** CD3NO2 and H2O+D2O_shigemi were removed from the default solvent list, as they are not in the standard IconNMR list (#368, Andrew again).
- **Landing page statistics** no longer count accounts that have never logged in, so the NMRium utilisation and the number of users active in the last 30 days are now closer to reality.

As with version 3.8.0, most of this was written with **[Claude Code](https://claude.com/claude-code)**, and that is how one maintainer gets through this many small requests in three months.

## Fixes

To be honest, the fixes probably matter more than the features this time.

- **Private racks are now private in the API too.** In version 3.8.0, a private rack was hidden only by the web page, and anybody who knew where to look in the API could still read its samples. The server now checks access itself, and a private rack is visible only to members of its group and to full administrators. If you use private racks, please upgrade. The gap turned up when Claude was updating the technical specification for version 3.8.0 and listed it there as a known constraint.
- **Booking an occupied holder on an instrument rack** is now refused, with an error that asks you to reset the queue, instead of booking a holder that is still in use.
- **Parameters edited for batch-submitted samples** were not stored, so the status table, the experiment history and resubmission showed none. They are now saved.
- **Exact structure search** missed matches when the same molecule had been written as a different SMILES string. Molecules are now compared as structures rather than as text.
- **Zip downloads** with the "use title" option no longer lose experiments when several datasets share the same title.
- **The session-expiry warning** from version 3.8.0, which is there to stop you losing your work, reloaded the page when it appeared, which lost any unsaved work in NMRium. Not quite the idea, and fixed now.
- **Utilisation statistics** no longer fail for date ranges with experiments whose recorded run time is over 999 hours.
- **Dataset titles** saved with newer NMRium versions are no longer cut short at the first hyphen.
- Last but not least, a handful of smaller fixes in batch submission, collections and user management.

:::tip Before you upgrade
- Version 3.8.1 requires spectrometer client v3.8.0. If you already run it, no client update is needed.
- If your facility uses CD3NO2 or H2O+D2O_shigemi, add them to `CUSTOM_SOLVENTS` in the backend env file.
- Experiments archived before this release with a run time over 999 hours are not corrected automatically. Utilisation statistics now count them as zero, but their grant costs still need a one-off database fix. Get in touch on **[Discord](https://discord.gg/YxwFuCJeJ9)** if you think this affects you.
:::

## A steering committee

The other news since my last post is not in the code at all. NOMAD now has a lightweight governance, and the **[Governance](../governance)** section of this website went live in November. The founding steering committee met on 28 October with representatives from Edinburgh, Imperial, Southampton and **[PSDI](https://www.psdi.ac.uk/)**, and Manchester and UCL have their seats too. The committee is advisory. Every lab that runs NOMAD in production has a seat, and its job is to make sure the labs that rely on NOMAD have a structured say in where it goes. The documents went through a two-week comment period before they were published.

The section has the **[governance document](../governance)** itself, the **[meeting notes](../governance/meetings/founding-meeting-2026-10-28)**, a **[contributing guide](../governance/contributing)**, a code of conduct and a public **[roadmap](../governance/roadmap)**. The roadmap is where this release came from. It has a list of improvements requested by labs, and the copy entry button, the night queue for all users and counting samples in the accounting were all on it. All three are in version 3.8.1.

## Documentation

- The **[server installation](../docs/getting-started/server-installation#mongodb-version)** guide now pins MongoDB to an explicit version in the example configuration. With an unpinned `mongo` image, `docker compose pull` can silently install a newer MongoDB that upgrades the database files, and the old version then refuses to start. If your docker-compose.yaml still says `image: 'mongo'`, it is worth changing it. There is also a new section on **[updating MongoDB](../docs/getting-started/server-installation#updating-mongodb)** safely, one major version at a time.
- The **[API documentation](../docs/getting-started/for-developers#api-documentation)** now covers the user and group management endpoints.

To conclude, version 3.8.1 is on **[GitHub](https://github.com/nomad-nmr/nomad-server/releases/tag/v3.8.1)** with full release notes, along with the usual **[installation instructions](../docs/getting-started/system-overview)**. Next on the roadmap is the first version of the NOMAD-NMR Hub, a website built with PSDI that will collect usage statistics from NOMAD instances, and OAuth 2.0 email authentication, before Microsoft retires basic authentication in 2027. As always, feedback from active or potential users is the thing I value most, so do get in touch. Merry Christmas and a happy New Year to all NOMAD users.
