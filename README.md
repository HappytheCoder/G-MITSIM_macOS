==============================================================================

                                   G-MITSIM
            Generative Multi-Agent Intelligent Traffic Simulation

                                    README
              A product of Tandis 24 Design Lab  |  Version 1.0
       info@tandis24designlab.com  |  https://www.tandis24designlab.com
==============================================================================

Traditional traffic microsimulation is static, opaque, and needs expert
scripting to change. G-MITSIM is more than a simulator: it is one you can talk
to.

Its AI operator teaches, analyses, and suggests what to do next. It changes
the simulation in real time: the network, the routing, the signals, the
vehicles. It can even add features that are not in its source code while the
simulation runs. And its AI drivers explain their own reasoning, so you see
what is happening inside the network, and why.

G-MITSIM brings together a full microscopic traffic simulator with a compiled
C++ physics engine, two language models (an AI operator that you talk to and
an AI driver that takes the wheel of individual vehicles), and patented
intelligent intersections that learn the network and guide the traffic, one
intersection at a time. It runs on macOS and on Windows with the same
interface on both, and it is free for education and academic research.

It is more than a simulation. It is one you can open up, question, learn from,
and direct.

IMPORTANT NOTICE
================

-   Do not download this software from any unofficial source.

-   Always obtain your activation key through the official [G-MITSIM activation key request form](https://docs.google.com/forms/d/e/1FAIpQLSc49lCIulH9hjWFDLZQiYdejN5Q82M8E-pKVCfDncynGYzYZA/viewform).

-   Review the included License Agreement before using
    the software.

-   G-MITSIM is licensed for research and education only. It is not licensed
    for commercial use.

-   The intelligent (I2I) routing implemented in G-MITSIM is patented in the
    United States and in Canada.

-   If you use G-MITSIM in any work that is shared with others, you must cite
    it (next section).

HOW TO CITE G-MITSIM
====================

Whenever you use G-MITSIM, its intelligent (I2I) routing, its sample network
or any of its results in a publication, thesis, dissertation, report,
presentation, poster, course material, dataset, software, website or any other
work shared with others, you must cite the software itself and the works below
for each part of the software that your work relies on. This is a condition of
the License Agreement (Section 8).

The software (always cite)
--------------------------

Djavadian, S. (2026). G-MITSIM: Generative Multi-Agent Intelligent Traffic
Simulation (Version 1.0) [Computer software]. Tandis 24 Design Lab.
https://www.tandis24designlab.com

Works to cite
-------------

[1] The tool and its methodology. Djavadian, S. (2026, September 15–16).
G-MITSIM: Generative multi-agent intelligent traffic simulation [Conference
poster presentation]. Third International Conference on Clean Mobility and
Energy, Ghent, Belgium.
https://ucdavis.app.box.com/s/rk34x5ecc0bhcue9rp7f5rsf8oatudsn

[2] Intelligent (I2I) routing, the patented method (US). Farooq, B., &
Djavadian, S. (2025). Distributed traffic management system with dynamic
end-to-end routing (U.S. Patent No. 12,264,928 B2). U.S. Patent and Trademark
Office. Granted April 1, 2025.
https://patents.google.com/patent/US12264928B2/en

[3] Intelligent (I2I) routing, the patented method (Canada). Farooq, B., &
Djavadian, S. (2024). Distributed traffic management system with dynamic
end-to-end routing (Canadian Patent No. 3,143,232 C). Canadian Intellectual
Property Office. Granted May 28, 2024.
https://patents.google.com/patent/CA3143232C/en

[4] Eco-routing. Djavadian, S., Tu, R., Farooq, B., & Hatzopoulou, M. (2020).
Multi-objective eco-routing for dynamic control of connected & automated
vehicles. Transportation Research Part D: Transport and Environment, 87,
102513. https://doi.org/10.1016/j.trd.2020.102513

BibTeX
------

    @misc{gmitsim,
      author       = {Djavadian, Shadi},
      title        = {{G-MITSIM}: {G}enerative {M}ulti-{A}gent {I}ntelligent
                      {T}raffic {S}imulation},
      year         = {2026},
      howpublished = {Tandis 24 Design Lab},
      note         = {Computer software, version 1.0.
                      \url{https://www.tandis24designlab.com}}
    }

    @misc{djavadian2026gmitsim,
      author       = {Djavadian, Shadi},
      title        = {{G-MITSIM}: Generative multi-agent intelligent traffic simulation},
      year         = {2026},
      month        = sep,
      howpublished = {Conference poster presentation, Third International Conference
                      on Clean Mobility and Energy, Ghent, Belgium},
      note         = {\url{https://ucdavis.app.box.com/s/rk34x5ecc0bhcue9rp7f5rsf8oatudsn}}
    }

    @misc{farooq2025i2i_us,
      author       = {Farooq, Bilal and Djavadian, Shadi},
      title        = {Distributed traffic management system with dynamic end-to-end routing},
      year         = {2025},
      howpublished = {U.S. Patent No. 12,264,928 B2, U.S. Patent and Trademark Office},
      note         = {Granted April 1, 2025.
                      \url{https://patents.google.com/patent/US12264928B2/en}}
    }

    @misc{farooq2024i2i_ca,
      author       = {Farooq, Bilal and Djavadian, Shadi},
      title        = {Distributed traffic management system with dynamic end-to-end routing},
      year         = {2024},
      howpublished = {Canadian Patent No. 3,143,232 C, Canadian Intellectual Property Office},
      note         = {Granted May 28, 2024.
                      \url{https://patents.google.com/patent/CA3143232C/en}}
    }

    @article{djavadian2020ecorouting,
      author  = {Djavadian, Shadi and Tu, Ran and Farooq, Bilal and Hatzopoulou, Marianne},
      title   = {Multi-objective eco-routing for dynamic control of connected \&
                 automated vehicles},
      journal = {Transportation Research Part D: Transport and Environment},
      volume  = {87},
      pages   = {102513},
      year    = {2020},
      doi     = {10.1016/j.trd.2020.102513}
    }

Acknowledgement
---------------

Where a work has an acknowledgements section, please state that the results
were produced with G-MITSIM, developed at Tandis 24 Design Lab. The sample
downtown Toronto network is cited with the same citation as the software, even
when it is used in another tool. The published models and methods of other
authors that G-MITSIM implements are listed later in this document; if your
work relies on one of them, cite its source as well.

WHAT MAKES G-MITSIM DIFFERENT
=============================

-   You can talk to it. Give the AI operator a goal in plain language. It
    reads the live state of the network, calls the simulator’s own tools (more
    than 70 of them) and confirms what changed.

-   It changes while traffic is moving. Traditional tools edit the network
    offline. Here nodes, links, routing rules, signals and parameters change
    while the simulation runs, and the run never stops.

-   It grows beyond its own source code. When no built-in function fits, the
    operator writes Python and runs it inside the live simulation: a new
    measurement, a new plot, a new feature.

-   Its drivers explain themselves. AI drivers take the wheel of individual
    vehicles and return, with every action, a reason in plain words. Every
    decision is logged and can be questioned.

-   Its intersections are agents. Patented intelligent intersections measure
    their own roads, exchange what they know with their neighbours, and guide
    vehicles one intersection at a time.

-   It teaches. Ask about fundamental diagrams, shock waves or time–space
    diagrams, and it explains them with the numbers from the simulation in
    front of you.

-   Nothing is hidden. Every link, node and vehicle can be inspected while it
    runs, and every model is open to adjustment.

PLATFORM ARCHITECTURE
=====================

G-MITSIM consists of five layers, all reached through a single graphical user
interface.

1.  Input layer. Everything you bring and set: a network from CSV,
    OpenStreetMap or SUMO, with its lane connections and turning movements;
    signal plans; demand, static or time-dependent; and your choice of routing
    model, lane-change model, traffic rules and parameters.

2.  Core physics engine. Moves the vehicles: car following, lane changing,
    routing, intersection control, incidents and emissions. It is written in
    C++ for speed.

3.  AI operator. The model you talk to. It reads the live simulation, calls
    its tools, edits the network and writes code.

4.  AI driver. Takes the wheel of individual vehicles, senses its surroundings
    and explains every decision.

5.  Output layer. Records it all: results, heatmaps, fundamental and
    time–space diagrams, and the AI decision logs.

The interface
-------------

-   The control panel along the bottom runs and displays the simulation, opens
    the analysis tools, edits the network, signals and parameters, and imports
    or exports networks and demand.

-   The centre shows the live microscopic simulation network, where any link,
    node or vehicle can be selected and inspected, with live statistics at the
    top right.

-   The left side holds the settings for the two AI models, the operator and
    the driver.

-   The chat, below them, is used to ask questions, give instructions and
    attach files.

THE AI OPERATOR
===============

The operator is the model you talk to. It runs on Claude or GPT models and
shows token use and cost as you go.

-   Edits the network live. Ask for a new node inside a city block, linked to
    two existing nodes: the node and its links appear, the intersection
    geometry is rebuilt, and the run never stops. Removal is refused while
    anything is still in use.

-   Changes routing at a single intersection. Tell it that at one node,
    vehicles bound for a given destination must leave through a given
    neighbour: it becomes a standing rule at that node. Close a link outright,
    and every vehicle whose path used it is rerouted immediately.

-   Changes control node by node. By default, intelligent intersections
    resolve conflicts without signals. The operator can install a fixed-time
    signal at a node, then switch it to adaptive. Yellow and all-red are
    computed from the intersection’s geometry, using the ITE formulas.

-   Writes and runs code inside the live simulation. A time series of network
    mean speed saved as a figure; a queue watchdog that checks every link
    every five simulated seconds and reports standing queues. Scripts run on
    simulation time, are saved for reuse, and can be stopped at any time.

-   Diagnoses the simulator itself. When the simulation produces a fault, the
    operator goes beyond the traffic state: it inspects the simulator’s own
    classes, methods and internal state, traces the fault to its source, and
    corrects it at run time with live Python. No restart is required.

-   Reads your files. Attach results as CSV, diagrams and other images, text
    and Python scripts. Attach the fundamental diagram and the history of a
    congested link: it reads both, explains what the data shows, identifies
    the bottleneck and recommends what to do next.

-   Builds a network from a hand drawing. Sketch the nodes and links, write
    the number of lanes and the speed limit on each road, and attach a photo.
    It builds a working traffic network, node by node and link by link, ready
    to simulate.

-   Is a teaching assistant. A student can ask about fundamental diagrams,
    shock waves or time–space diagrams, and the operator explains them with
    the numbers from the live simulation. It can also explain its own tools
    and how to use them.

-   Keeps a record. Every change the operator makes is listed and can be
    undone.

THE AI DRIVER
=============

The second model is the AI driver. It drives the pink vehicles on the map.

-   It senses, decides and explains. It receives a sensor snapshot of its
    surroundings and returns an acceleration, a lane change, and a reason in
    plain words.

-   It does not plan a route. It knows only its origin and its destination.
    The intelligent intersections guide it, one intersection at a time, and
    their advice appears in blue on the map.

-   It has its own settings: its model, its data interval, time
    synchronisation, memory, and its authority at intersections.

-   Every decision is logged, so the operator, or you, can ask a driver why it
    acted.

-   You can speak to a driver directly, through the direct line to a driver in
    the AI panel.

-   It can use the same model as the chat or a smaller, cheaper one, from
    OpenAI or Anthropic.

INTELLIGENT INTERSECTIONS AND I2I ROUTING (PATENTED)
====================================================

The guidance that vehicles receive comes from G-MITSIM’s patented
intersection-to-intersection (I2I) routing.

-   Every intersection is an agent.

-   It measures the cost of its own incoming roads and exchanges packets with
    its neighbours.

-   At its first update, an intersection knows only the roads around it. A few
    updates later it knows the whole network, and it keeps refreshing those
    costs as traffic changes.

-   The inspector shows an agent learning, update by update.

-   By default, intelligent intersections also resolve conflicts between
    vehicles without signals.

SIMULATION MODELS
=================

Every model is open to adjustment, by hand in the Parameters window or through
the operator, while the simulation runs.

-   Car following: the Intelligent Driver Model.

-   Lane changing: two models, SUMO’s LC2013 and MOBIL.

-   Routing: three strategies: shortest path, eco-routing, and
    intersection-to-intersection (I2I) routing.

-   Intersection control: intelligent intersections, fixed-time signals,
    actuated signals and adaptive signals, set node by node.

-   Emissions: greenhouse gas from an operating-mode model that depends on
    speed and acceleration, used in the results and in eco-routing.

-   Vehicles: cars, buses, trucks, ambulances and fire trucks, with driving
    personas.

-   Incidents: accidents that block lanes, and the response of the traffic
    around them.

INSPECTION AND ANALYSIS
=======================

-   Click a link for its live statistics and its time–space diagram.

-   Click a node for its control mode and its queue.

-   Tag any vehicle to follow it across the map in its own colour, with its
    own trajectory diagram.

-   The network heatmap colours every link by speed, delay, travel time or
    emissions, as a snapshot or live.

-   Fundamental diagrams per link and for the whole network.

-   Vehicles coloured by speed, delay, destination or driving persona.

-   Every run exports network statistics, a vehicle manifest and full
    trajectories as CSV.

-   Recording of the simulation as MP4 video (needs FFmpeg) or GIF animation.

YOUR OWN NETWORKS AND DEMAND
============================

-   Networks: OpenStreetMap files with a road-type filter, SUMO network files,
    and CSV.

-   Demand: origin–destination matrices; constant or dynamic, with time
    windows that each have their own origin–destination matrix, entered as
    exact vehicle counts or as flows.

-   Signal plans of your own.

-   A built-in example: part of downtown Toronto, with 76 nodes and 223 links.
    It is only an example: everything G-MITSIM does applies equally to a
    network of your own.

INSTALLATION
============

1.  Fill out the G-MITSIM activation key request form. Choose your operating
    system (macOS or Windows) in the form. Your activation key is sent to you
    by e-mail.

2.  Download the G-MITSIM package for your operating system. The macOS package
    contains the Installation Guide, the README file, the License file and the
    G-MITSIM application. The Windows package contains the Installation Guide,
    the README file, the License file, the G-MITSIM software as a zipped
    folder, and the ffmpeg folder.

3.  Follow the Installation Guide for your platform: G-MITSIM Software
    Installation Guide (Windows) or G-MITSIM Software Installation Guide
    (Mac).

4.  On first launch, accept the License Agreement and enter your activation
    key.

5.  Optional: set up FFmpeg if you want to save recordings as MP4 video. On
    Windows it is already in your package, in the ffmpeg folder; on macOS it
    is installed with Homebrew. The Installation Guide explains how.

When G-MITSIM starts
--------------------

A Command Window (Windows) or Terminal window (Mac) opens together with
G-MITSIM. Do not close it. It may take a few minutes for the application to
appear. The window stays open while G-MITSIM is working and shows its
messages, warnings and errors. Closing it closes G-MITSIM.

Near its top, the lines Using C++ IDM: True and Using C++ Core: True confirm
that the fast C++ engine is on. If a line says False, the C++ engine is not on
and G-MITSIM runs on its slower Python engine: see the Installation Guide.

USAGE
=====

The complete user guide is inside the application: press Instructions on the
start screen. It covers the main window and toolbar, input file formats,
demand, parameters, traffic signals, routing, I2I routing, incidents, the AI
operator, AI-driven vehicles, output files and how the statistics are
computed.

ACTIVATION KEY
==============

G-MITSIM is free for research and education and is activated with a personal
activation key.

-   To get a key, fill out the G-MITSIM activation key request form.

-   A key is personal: each person, including each student in a class or
    research group, needs his or her own.

-   A key works on up to two computers, for example a desktop computer and a
    laptop.

-   A key is issued for one operating system (macOS or Windows); to use both,
    request a key for each.

-   A key is valid for one year from its first activation and is renewed free
    of charge for research and education.

-   “Deactivate this computer” on the start screen frees a place on your key,
    so that you can move G-MITSIM to another computer.

-   An internet connection is needed to activate; afterwards G-MITSIM works
    for up to 30 days between license checks.

AI FEATURES: OPENAI GPT AND ANTHROPIC CLAUDE INTEGRATION
========================================================

The AI operator and the AI driver rely on the official APIs of OpenAI and
Anthropic. These features require users to provide their own API keys, and all
data is transmitted directly between the user’s computer and the selected
provider.

Important usage notes
---------------------

-   G-MITSIM does not supply API keys. Users must provide their own and are
    fully responsible for managing access, usage and billing with OpenAI and
    Anthropic.

-   API keys are used only for direct requests from the software to the
    provider. No keys, prompts, files or simulation data are sent to G-MITSIM
    or to Tandis 24 Design Lab.

-   If you choose to save an API key, it is stored as an unencrypted text file
    in the G-MITSIM output folder on your own computer. Treat it as you would
    a password.

-   Your messages and conversation history, the files and images you attach,
    and information about the simulation (network, demand, signals, vehicles,
    statistics, results) are sent to the provider you selected, together with
    your IP address.

-   The token counts and cost figures shown in the application are estimates
    only. Always check your actual usage and spending on the provider’s own
    platform.

-   The responses of AI models may be inaccurate, incomplete or unsuitable. At
    your request the AI operator can change the simulation and can write and
    run scripts on your computer, and AI-driven vehicles act on decisions made
    by an AI model. Review everything the AI features produce or do.

-   Do not send private, personal, confidential or otherwise sensitive
    information through the AI features.

-   G-MITSIM is not liable for any consequence related to API billing, data
    retention, model behaviour or privacy risks arising from the use of these
    external services.

-   The simulator itself (networks, demand, signals, routing, inspection,
    analysis, results) works without an API key.

Please review the terms of use and the privacy policies of OpenAI and
Anthropic for full details.

PRIVACY & DATA USAGE
====================

-   Local simulation: the simulation runs entirely on your own computer. Your
    networks, demand, results and files are not transmitted.

-   Activation and license checks: to activate, and each time the license is
    checked at start-up, G-MITSIM sends only your activation key, a one-way
    hash that identifies the computer (not the computer’s own identifier), the
    type of operating system and the version of the License Agreement you
    accepted. The dates of activation, of your acceptance and of the last
    check are recorded.

-   Request form: the details you enter when you request a key (name, e-mail,
    institution, role, country, intended use, operating system).

-   What it is used for: only to issue keys, activate the software, check
    licenses, record acceptance of the License Agreement, prevent misuse, and
    contact you about your key or important updates.

-   Never sold or shared: your information is never sold, rented or traded,
    and it is not shared with any third party.

-   Removal on request: you may ask at any time to see, correct or delete your
    information by writing to info@tandis24designlab.com.

-   AI features: when you choose to use them, data is sent directly from your
    computer to OpenAI or Anthropic and never passes through G-MITSIM.

The full statement is Section 3 (Data Privacy) of the License Agreement.

THIRD-PARTY METHODS, DATA, LIBRARIES AND ACKNOWLEDGMENTS
========================================================

G-MITSIM builds on published work and on open-source software. They remain the
work of their authors and are credited here. If your work relies on one of
these parts of G-MITSIM, cite its source as well as G-MITSIM.

Published models and methods implemented in G-MITSIM
----------------------------------------------------

[5] Car-following (Intelligent Driver Model, IDM). Treiber, M., Hennecke, A.,
& Helbing, D. (2000). Congested traffic states in empirical observations and
microscopic simulations. Physical Review E, 62(2), 1805–1824.
https://doi.org/10.1103/PhysRevE.62.1805

[6] Lane changing, MOBIL option. Kesting, A., Treiber, M., & Helbing, D.
(2007). General lane-changing model MOBIL for car-following models.
Transportation Research Record, 1999(1), 86–94.
https://doi.org/10.3141/1999-10

[7] Lane changing (default model) and turning movements, after SUMO. Lopez, P.
A., Behrisch, M., Bieker-Walz, L., Erdmann, J., Flötteröd, Y.-P., Hilbrich,
R., Lücken, L., Rummel, J., Wagner, P., & Wießner, E. (2018). Microscopic
traffic simulation using SUMO. In 2018 21st International Conference on
Intelligent Transportation Systems (ITSC) (pp. 2575–2582). IEEE.
https://doi.org/10.1109/ITSC.2018.8569938

[8] Lane changing (default model), after SUMO’s lane-changing model. Erdmann,
J. (2015). SUMO’s lane-changing model. In M. Behrisch & M. Weber (Eds.),
Modeling mobility with open data (pp. 105–123). Springer.
https://doi.org/10.1007/978-3-319-15024-6_7

[9] Gap acceptance and intersection control. Transportation Research Board.
(2022). Highway capacity manual: A guide for multimodal mobility analysis (7th
ed.). The National Academies Press.
https://www.nationalacademies.org/publications/26432

[10] Emissions. U.S. Environmental Protection Agency. (2018). Motor Vehicle
Emission Simulator: MOVES2014b. Office of Transportation and Air Quality, Ann
Arbor, MI. https://www.epa.gov/moves/previous-moves-versions-and-documentation

[11] Adaptive signal control. Varaiya, P. (2013). Max pressure control of a
network of signalized intersections. Transportation Research Part C: Emerging
Technologies, 36, 177–195.

[12] Default value of travel time in eco-routing. U.S. Department of
Transportation. (2025). Benefit-cost analysis guidance for discretionary grant
programs (December 2025), Table A-2.

[13] Default GHG cost in eco-routing. California Air Resources Board &
Gouvernement du Québec. (2026). California Cap-and-Invest Program and Québec
Cap-and-Trade System, Joint Auction #48 (August 19, 2026), summary results.

These are references [5] to [13] of the License Agreement, which gives them in
full.

Data you can load
-----------------

-   OpenStreetMap data (© OpenStreetMap contributors, Open Database License).

-   SUMO network and demand files.

Open-source software used by G-MITSIM
-------------------------------------

-   Python and Tk – the application and its windows

-   NumPy – numerical computation

-   Matplotlib – the map, plots and recordings

-   Shapely – geometry of roads and intersections

-   Pillow – images

-   pybind11 – the link between Python and the C++ engine

-   The official OpenAI and Anthropic Python libraries – the AI features

-   FFmpeg – MP4 video export (a copy is provided in the ffmpeg folder of the
    Windows package; on macOS it is installed by the user with Homebrew)

Each of these is maintained independently by its own developers and is subject
to its own license terms. None of them is developed, maintained or endorsed by
Tandis 24 Design Lab, and their availability depends on their developers. If a
feature stops working because one of them has changed, please let us know with
the Feedback button in the application.

ACCEPTABLE USE
==============

By using G-MITSIM, you agree to:

-   Use the software for research and education only, and not for any
    commercial use

-   Cite the software, and the relevant works listed above, in any work that
    uses it, its sample network or its results

-   Use the software for lawful purposes only

-   Not share, publish, sell or transfer your activation key, and not
    redistribute the software

-   Not reverse engineer, decompile, disassemble or modify the software, and
    not extract its program code by any means, including with AI tools

-   Not re-implement, port or reproduce I2I routing in any other software,
    hardware or system

-   Not remove or circumvent the activation and license checks

-   Comply with the terms of the AI providers whose services you choose to use

-   Not rely on simulation results for the design, operation or safety
    assessment of real traffic infrastructure

For the complete terms and restrictions, please refer to the full License
Agreement included with the software.

SUPPORT AND CONTACT
===================

For support, activation keys and renewals, feature requests, bug reports,
commercial licensing or general inquiries:

-   E-mail: info@tandis24designlab.com

-   Website: https://www.tandis24designlab.com

-   Activation keys: the G-MITSIM activation key request form

-   Feedback: the Feedback button in the main toolbar of the application

LICENSE
=======

This software is distributed under the terms of the accompanying G-MITSIM
Research and Education License, version 1.0. Please read it thoroughly before
installing or using the software. It is available:

-   In the file GMITSIM_LICENSE.txt included with the software

-   In the application: it is shown before activation, and under the License
    button on the start screen, where it can be saved as a PDF or printed

Key points from the License Agreement
-------------------------------------

-   Personal, non-exclusive, non-transferable license for research and
    education only

-   Any commercial use requires a separate written commercial license from the
    Licensor

-   Activation with a personal key, on up to two computers, for one operating
    system, for one year (renewable)

-   Citation of the software and of the relevant works is required in any work
    that uses it

-   No modification, reverse engineering, re-implementation of I2I routing or
    redistribution

-   Software provided “as is”, without warranties

-   User responsible for compliance with the terms of the AI providers and for
    all API costs

Patents
-------

-   United States Patent No. 12,264,928 B2. Distributed traffic management
    system with dynamic end-to-end routing. Inventors: B. Farooq and S.
    Djavadian. Granted April 1, 2025.

-   Canadian Patent No. 3,143,232 C. Distributed traffic management system
    with dynamic end-to-end routing. Inventors: B. Farooq and S. Djavadian.
    Granted May 28, 2024.

Licensor
--------

Shadi Djavadian, operating as Tandis 24 Design Lab. Commercial licensing and
permissions: info@tandis24designlab.com.

NO AFFILIATION
==============

This software is not affiliated with, endorsed by, or in any way officially
connected with OpenAI, Anthropic, the Eclipse Foundation (Eclipse SUMO), the
OpenStreetMap Foundation, the U.S. Environmental Protection Agency, or any of
their subsidiaries or affiliates. All product and company names are trademarks
or registered trademarks of their respective holders. Use of them does not
imply any affiliation or endorsement.

==============================================================================
                        
                        Thank you for using G-MITSIM!
                 G-MITSIM, a product of Tandis 24 Design Lab
                         Developed by Shadi Djavadian

       info@tandis24designlab.com  |  https://www.tandis24designlab.com
                  © 2025–2027 G-MITSIM. All Rights Reserved.
==============================================================================
