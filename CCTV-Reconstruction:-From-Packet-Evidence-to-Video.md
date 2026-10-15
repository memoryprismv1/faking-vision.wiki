# CCTV Reconstruction: From Packet Evidence to Video

## Overview

This experiment reconstructed a continuous video presentation from a set of Faking Vision (FV) packet records, snapshots, and Temporal Data (TD).

The aim was not simply to draw bounding boxes around vehicles or produce a plausible-looking surveillance clip. It was to turn preserved visual observations and temporal records into a reconstruction while keeping the relationship between source evidence and output inspectable.

**The reconstruction is an artefact derived from packet evidence, not proof that every event or object identity has been resolved correctly.**

## The problem

Visual evidence collected across multiple time periods is not automatically a coherent account of what happened. Observations may overlap, gaps may remain, and an object visible in one observation may not be confidently identifiable in another.

A reconstruction can conceal these problems if it silently fills gaps, invents intermediate events, or treats uncertain identities as established facts.

The experiment therefore treated the packet records—not the generator's assumptions—as the basis for reconstruction.

## The approach

The experiment retained three packet collections:

- `PKT-CCTV-001`
- `PKT-CCTV-002`
- `PKT-CCTV-003`

The reconstruction used the available snapshots and Temporal Data (TD) records to produce a video artefact. Packet evidence and the reconstructed output were retained together so the result could be inspected in relation to its source records.

The source surveillance material was identified as the Wikimedia Commons file [[BLK-HDPTZ12 Security Camera Parkng Lot Surveillance Video](https://commons.wikimedia.org/wiki/File:BLK-HDPTZ12_Security_Camera_Parkng_Lot_Surveillance_Video.webm)](https://commons.wikimedia.org/wiki/File:BLK-HDPTZ12_Security_Camera_Parkng_Lot_Surveillance_Video.webm).

The three original source segments are not included in the repository because of GitHub file-size restrictions. The reconstructed MP4 is available in the experiment directory.

## What the reconstruction demonstrates

The experiment demonstrates a practical route from packet evidence to a playable reconstruction artefact.

It also illustrates an important distinction: **reconstructing a visual record is not the same as resolving every uncertainty in that record.**

A video can be generated while questions about correspondence, identity, temporal continuity, or missing evidence remain open. Those questions must remain visible rather than being silently converted into certainty by the rendering process.

## What it does not establish

This experiment should not be described as a fully validated FV compilation.

- The reconstruction was not produced by a verified end-to-end FV compiler run.
- The three original source segments are unavailable in the repository.
- No exhaustive frame-by-frame independent audit is claimed here.
- Unresolved correspondence or event questions are not settled merely because a video was produced.

These limits are part of the experiment's provenance, not reasons to discard the artefact.

## Artefacts

The experiment directory contains the reconstruction video, the three packet collections, and documentation of the process and source availability.

Start with the experiment directory:

[`[PACKETS/examples/videos/CCTV_Snapshot_TD_Reconstruction_Experiment/](https://github.com/memoryprismv1/faking-vision/tree/main/PACKETS/examples/videos/CCTV_Snapshot_TD_Reconstruction_Experiment)`](https://github.com/memoryprismv1/faking-vision/tree/main/PACKETS/examples/videos/CCTV_Snapshot_TD_Reconstruction_Experiment)

The reconstruction file is:

`FV_CCTV_snapshot_TD_reconstruction.mp4`

## Why this matters for Faking Vision

Faking Vision aims to preserve useful visual information and its provenance, not merely produce plausible images or descriptions.

This experiment makes the distinction concrete: packet evidence can support a reconstruction, but the reconstruction must not be mistaken for independent evidence that all of its contents are correct.

The packet remains the evidence-bearing record. The video is a derived representation that can be inspected and audited against it.

## Status

**Reconstruction artefact available; full validation and independent audit not claimed.**