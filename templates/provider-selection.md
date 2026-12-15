# Choosing a provider for {community}

This template sets out how to choose the company that stores {community}'s recordings, runs the server and trains the models. Write the comparison down, so that anyone, including the community, can check it or redo it.

It gives criteria and a blank table. It names no provider and no price. Prices and policies change: check each provider's own pages on the day you decide, and write down the day.

The choice is not final until {community} agrees where its data is held. The provider and region are named to every speaker in the consent explanation.

## What is needed

At the scale of one community:

- **Storage:** storage for audio that works like Amazon S3 ("S3-compatible"), from a few gigabytes to tens of gigabytes.
- **A server:** one small server that is always on, for the upload service and the dashboard. When this template was written, 1 CPU, 2 GB of memory and 20 GB of disk was enough to start.
- **Training:** a graphics processor (GPU), rented by the hour for a few hours at a time, started and stopped from code.

Storage and the server can be at one provider and training at another. If they are, both are named to speakers.

**Decide:** whether storage, the server and training must all be with one provider in one region.

## Must have

A provider that fails any of these is ruled out.

1. **Nothing that ties you to it.** The deployment uses only plain S3 storage and ordinary servers or standard Kubernetes, so the community can move it to another provider or to its own machines.
2. **GPUs by the hour, started from code.** Monthly rentals and setup fees fail this test.
3. **S3-compatible storage**, with versioning that can be turned off, so a deleted recording is really gone.
4. **A data processing agreement** under {privacy law}, in which the provider agrees to process the data only for {data holder}.

**Decide:** whether to add any must-have of your own, such as "no office or parent company in a named country".

## Weighed

Score each criterion for each provider. Agree the weights before you score.

| Criterion | Why it matters | Weight |
|---|---|---|
| **Jurisdiction:** where the provider is based, who owns it, and whether it has a parent, subsidiary or data centre in another country | Some speakers may have family in danger. A foreign law can compel a provider to hand over data held anywhere | **Decide** |
| **Privacy record:** a transparency report, a published policy on requests from police and governments, how long it keeps logs | Shows how the provider behaves when asked for data | **Decide** |
| **Security checks:** independent certifications, such as ISO 27001 or SOC 2 | Someone outside the provider has checked its security | **Decide** |
| **Regions:** where the data can sit, and how far that is from the phones | Where the data is held is named to speakers; distance affects upload speed | **Decide** |
| **Price:** storage, data sent out, a small server, GPU hours | Usually small at this scale | **Decide** |
| **Track record:** years operating, major outages or incidents, and how it handled them | Whether the provider is likely to still be here, and how it handles failure | **Decide** |

## Comparison

Copy this table, add a row for each provider you consider, and cite the page each fact came from. Mark anything you could not confirm, for example **[unverified]**.

| Provider | Jurisdiction | Regions | Nothing that ties you to it | Storage | GPUs by the hour | Data processing agreement | Privacy record | Security checks | Price | Track record | Source and day checked |
|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | | |
| | | | | | | | | | | | |
| | | | | | | | | | | | |

## Ruled out

| Provider | Which must-have it fails, or why it was weighed out |
|---|---|
| | |

## Before deciding

- Confirm every price and every policy on the provider's live pages.
- Ask each provider on the short list, in writing, for its policy on requests from police and governments, and how long it keeps logs.
- Ask a lawyer whether any foreign law can reach a provider with a parent, subsidiary or data centre abroad.
- Check that the server can run on that provider in a way rlp-backend supports. When this template was written, those were Docker on one ordinary server, or a standard Kubernetes cluster, each with an S3-compatible bucket.
- Put the short list to {community}: where the data would be held, and why.

## Decision

- **Decide:** {provider} and {region} for storage and the server.
- **Decide:** {training provider} and {training region} for training.
- **Decide:** who may change the provider or region later, and how speakers are told first.

Record the decision, the day, and who agreed it.
