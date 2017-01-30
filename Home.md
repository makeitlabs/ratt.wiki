# MakeIt Labs RATT - _RFID All The Things_

## Background

MakeIt Labs has experienced a 100% growth in membership in a span of about 15 months.  In the past, word-of-mouth and the honor system were just barely sufficient to control access to much of the equipment and tools available at the Lab.  A few pieces of equipment had RFID lockouts, but most did not.  These systems were either standalone systems (e.g. laser cutter, MakerBot), or integrated with the now-defunct Google Apps-based RFID system (short-lived wood shop door control).

As the membership has grown, the organization has adapted by instituting Resource Managers.  These individuals are responsible for managing areas or individual pieces of equipment.  Resource Managers are responsible for setting policies, training members, and maintaining the equipment for their area.  With the drastic increase in membership size, incidents of equipment misuse and unreported damage have increased as the equipment sees more overall usage.  Centrally managed, fine-grained electronic lockout/control of equipment has been a long-term desire that has finally risen to the top of the priority queue.

Coincident with the move to the new building in early 2016, unmaintainable legacy RFID control systems that controlled building access were phased out and replaced.  The old system had numerous problems not worth discussing here, but of note is that the new system was designed with the eventual goal of incorporating equipment/tool access.  The system is based around a database-driven backend (see [authbackend](https://github.com/makeitlabs/authbackend)) that resource access control nodes can periodically poll to obtain Access Control Lists (ACL).  The first access control nodes developed were based on Raspberry Pi, and have been reliably controlling building access since early 2016 (see [doorbot](https://github.com/makeitlabs/doorbot)).

## Overview

The goal of RATT is to create a low-cost access control node that builds on the work that has already been done.  The nodes are a proven and tested platform of hardware and firmware providing enough flexibility to make them adaptable to a variety of applications.  Each tool or piece of equipment has unique needs that demand customization to create a safe and reliable access control method.  

The RATT platform standardizes the elements that do not change across applications (e.g. wifi networking, ACL download via encrypted/authenticated https, user interface elements such as display & buttons).  A corollary output of the RATT project is to analyze various access control scenarios and create an application taxonomy.  The aim is to categorize access control scenarios into a "reasonable" number of standardized models, and build reusable hardware & firmware solutions that can be deployed against these scenarios when additional tools/equipment are brought under access control.
