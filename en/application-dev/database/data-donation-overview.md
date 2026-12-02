# Data Donation Overview
<!--Kit: ArkData-->
<!--Subsystem: DistributedDataManager-->
<!--Owner: @weixin_40768329-->
<!--Designer: @CynthiaYeh-->
<!--Tester: @logic42; @zhaofangyuan-->
<!--Adviser: @ge-yafang-->
<!-- md-trans-meta sourceCommit=7830c186e5008ee1ddb1536425984ec49ebf6a71 translatedAt=2026-11-30T09:20:08.209Z nl=1 -->

## Overview

Data donation allows apps to subscribe to the data they need from the system. Apps can obtain data relevant to their business for scenarios such as business analysis without collecting the data themselves.

## Working Principles

Data donation works as follows:

1. The app configures subscription information and subscribes to data donation events.
2. The system collects and processes data based on the subscription information.
3. The system returns the data processing results to the app through a callback.
4. The app unsubscribes when it no longer needs to receive data.

For the operations and parameters involved in each step, see [Address Data Donation (ArkTS)](address-donation-sys.md).

## Capabilities

Currently, address data donation is available, allowing apps to subscribe to address data update events for commute navigation scenarios. For details, see [Address Data Donation (ArkTS)](address-donation-sys.md).

The specific data donation capability determines its scope of use, supported business scenarios, data collection and reporting conditions, and device and permission requirements.
