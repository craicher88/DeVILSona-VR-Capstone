
# DeVILSona — VR Customer Archetype Learning Platform

DeVILSona is an immersive virtual reality learning platform developed collaboratively by a three-person Arizona State University Computer Science capstone team for the FSE100 DeVILS program.

Built in Unreal Engine 5 and designed for Meta Quest, the platform allows engineering students to speak with an AI-driven customer archetype and experience interactive scenarios based on that customer's daily life and challenges.

The project was developed across two semesters from August 2025 through May 2026.

My primary responsibilities included scenario design and implementation, VR interaction systems, Blueprint gameplay logic, character integration, extensions to existing C++ systems, debugging, technical documentation, and integrated testing.

**Project Type:** Collaborative, sponsor-driven Computer Science capstone

**Technologies I Worked With:** C++, Unreal Engine 5, Blueprints, MetaHuman, Meta Quest, Oculus Lip Sync, Niagara, Figma, Autodesk Maya, Git, GitHub, MkDocs

**Repository Type:** Technical portfolio case study focusing on my individual contributions. Original project source code is not included.

## Project Links

- [Personal Demo — Interview + Driving Scenario](https://www.youtube.com/watch?v=BZ-0NvRNGX0)
- [Original Figma Prototype](https://www.figma.com/proto/Bdi6wjxaKxjFydbq6f0LLl/FSE100-VR-Customer-Archetypes-Updated-Sprint-2?node-id=0-1&t=I8sGDLra2nKcCq5p-1)
- [Official DeVILSona Documentation](https://fse100capstone.github.io/DeVILSona-docs/)
  - [Driving Scenario — Developer Guide](https://fse100capstone.github.io/DeVILSona-docs/developer-guide/driving-scenario-overview/#educator-sponsor-guide)
  - [Driving Scenario — Student/User Guide](https://fse100capstone.github.io/DeVILSona-docs/user-guide/scenario2-drivingtoajobinterview/#developer-knowledge-base)
- [ASU Capstone Showcase](https://showcase.asucapstone.com/survey/10552)

The personal demo shows me using the final Windows desktop build with a Meta Quest headset connected through Meta Horizon Link, including an interview with Military Veteran Mike and a complete playthrough of the **Driving to a Job Interview** scenario.

The original Figma prototype shows the early interaction flow and interface concepts I created before the experience was implemented in Unreal Engine.

The official DeVILSona documentation is the team's shared public documentation site, covering system architecture, implementation, deployment, troubleshooting, user guidance, and development details. The two Driving Scenario links point directly to documentation covering the scenario I designed and developed.

The ASU Capstone Showcase page contains the team's official project overview and showcase video.

## Project Overview

The FSE100 DeVILS project asks student teams to work with an assigned customer archetype, interview that customer, and identify a meaningful problem they can design a solution for.

Traditionally, students receive a written customer profile and interview a professor or teaching assistant role-playing the customer. DeVILSona was designed to make that process more immersive and representative of interacting with the actual archetype by giving students a visually realized, research-backed customer they could speak with directly and experience within realistic scenarios.

Rather than relying only on written descriptions or faculty role-play, students could ask an AI-driven version of the customer questions in real time and experience challenges drawn from that person's daily life. The goal was to give students richer context for understanding the customer's needs and help them identify problems worth solving for their course project.

The original capstone project provided **10 possible customer archetypes** for development. Our team selected **Military Veteran Mike** as the prototype archetype and focused on building a complete foundation around his experience. The resulting system was designed so that future capstone teams could expand the platform by developing experiences for the remaining archetypes.

Military Veteran Mike is a veteran adjusting to civilian life after losing his right arm in combat and using a prosthetic limb. His provided archetype identified challenges involving transportation, meal preparation, grooming, employment, recreation, home maintenance, physical fitness, and other aspects of daily life.

### Interview and Scenario Selection

The main interview environment allows students to speak with Mike and then transition into interactive scenarios based on his daily-life challenges.

![Military Veteran Mike interview environment and scenario selection](assets/screenshots/interview.png)

*Shared team-developed interview environment and scenario-selection interface, featuring the MetaHuman character and character-animation functionality I contributed. The initial experience flow and interface concepts were established through my Figma prototype.*

## My Role

**Scenario Design, VR Gameplay Systems, Character Integration, and Software Development**

My individual contributions included:

- Created the original Figma prototype that helped establish the experience flow and interface structure later implemented in Unreal Engine.
- Conducted research into Military Veteran Mike's needs and experiences and designed eight potential interactive scenarios based on his daily-life challenges.
- Helped determine how the written customer archetype could be translated into interactive experiences that supported the problem-discovery goals of the FSE100 project.
- Owned the end-to-end development of **Driving to a Job Interview**, including scenario design, world building, asset procurement and integration, interaction design, Blueprint gameplay logic, objective flow, HUD systems, lighting, audio, Niagara effects, testing, debugging, and final integration.
- Replaced the earlier character implementation with a MetaHuman version of Mike to improve realism and visual quality.
- Integrated Mike's prosthetic arm into the MetaHuman character and resolved mesh, clothing, and presentation issues associated with the prosthesis.
- Implemented Oculus Lip Sync and refined facial and body animation behavior for spoken AI responses.
- Extended teammate-developed C++ AI and audio systems to support scripted spoken dialogue, per-exchange persona voice switching, and Oculus Lip Sync integration.
- Diagnosed and resolved an audio feedback issue in which the conversational AI responded to its own generated speech by modifying existing audio processing code to gate microphone input during AI audio playback.
- Successfully built a standalone Meta Quest APK that retained MetaHuman character integration, animation, and working Oculus Lip Sync, overcoming deployment limitations that would otherwise have required reverting to an earlier character implementation. This build became the team's final standalone APK.
- Authored technical reference documents and user guides within the team's shared MkDocs documentation site, covering scenario development, implementation details, platform limitations, character and lip-sync integration, Android packaging, and troubleshooting.
- Collaborated within a three-person Agile/Scrum team using a shared GitHub codebase, pull requests, and peer code reviews, contributing to integrated testing, troubleshooting, deployment, and final project delivery.

## Driving to a Job Interview

My largest individual contribution was the full design and implementation of the **Driving to a Job Interview** scenario.

The scenario places the player in Mike's perspective as he prepares to drive along a designated route to a job interview. It was based in part on the transportation and employment challenges identified in Mike's customer archetype.

The experience guides the player through **23 interactive objectives**, including:

- entering the vehicle
- fastening the seatbelt
- starting the vehicle
- shifting between park, reverse, and drive
- operating headlights and high beams
- using windshield wipers
- operating turn signals
- responding to a phone call
- responding to events during the drive
- parking and completing the arrival sequence

The scenario was designed to help students consider accessibility, independence, transportation, and vehicle-control design from the perspective of a customer adapting to the use of a prosthetic arm.

Development included the complete scenario environment, vehicle interactions, Blueprint gameplay logic, objective and progression systems, HUD and instructional UI, lighting, audio, visual effects, dialogue behavior, and final integration.

### Scenario Environment

The scenario begins outside Mike's home and transitions from preparation into a guided drive through the environment.

![Driving scenario environment](assets/screenshots/driving-scenario-environment.png)

### Interactive Objective System

The player completes a sequence of guided interactions using VR controls. The HUD communicates the current objective, progress through the scenario, and instructions for each interaction.

![Objective 1 - Open the driver's-side door](assets/screenshots/driving-scenario-objective1.png)

Later objectives combine vehicle controls, environmental conditions, and instructional feedback while the player is actively driving.

![Objective 7 - Vehicle controls during the drive](assets/screenshots/driving-scenario-objective7.png)

### Scenario Completion

After completing the full sequence of objectives and reaching the interview destination, the player is presented with a completion screen and options to return to the main menu or continue to another scenario.

![Driving scenario completion screen](assets/screenshots/scenario2-complete-screen.png)

## Technical Implementation

### Objective Progression and Instructional UI

The driving scenario was organized into 23 objectives that guided the player through vehicle entry, preparation, driving interactions, environmental events, parking, and scenario completion.

I developed Blueprint-based objective progression systems and HUD widgets that presented the current objective, progress, interaction instructions, and scripted dialogue.

Objective completion was coordinated with vehicle interactions, scenario events, and dialogue behavior to control progression through the experience.

The implementation used Blueprint event logic, enumerations, data tables, and widget components to organize objective and dialogue behavior.

### Interactive Vehicle Systems

I designed and implemented VR interaction behavior for vehicle components, including:

- Driver-side door
- Ignition
- Gear shift knob
- Steering wheel
- Seatbelt
- Turn signals
- Headlights and high beams
- Windshield wipers
- Phone interactions

Implementation involved VR controller input, collision and overlap detection, object rotation, interaction states, movement thresholds, Blueprint timelines, and event-driven logic.

For example, the gear shift interaction required coordinating controller input, rotational movement, and discrete vehicle states to support transitions between Park, Reverse, and Drive.

The interactions were designed around the challenges of operating vehicle controls primarily with one hand.

### Guided Driving and Scenario Events

I implemented spline-based vehicle movement, waypoint transitions, and scripted scenario events to coordinate the driving sequence with player objectives.

The vehicle followed a designated route, while scenario progression controlled when the player was required to complete specific interactions.

This required coordinating vehicle movement, objective completion, dialogue playback, instructional feedback, and transitions between driving and stationary sequences.

### Environmental Systems

Environmental development included world building, lighting, audio, Niagara rain effects, windshield effects, and interactive vehicle controls.

Rain was incorporated into the driving scenario to create additional interaction requirements involving windshield wipers and visibility.

These systems required integrating environmental changes with vehicle behavior and objective progression rather than treating the visual effects as isolated components.

### C++ Development, Debugging, and System Integration

The capstone's underlying conversational AI and audio architecture was developed by teammates.

I worked within those existing C++ systems to extend functionality for scripted spoken dialogue, persona voice switching, and character lip-sync integration.

One significant issue occurred when the conversational AI detected its own generated speech through the microphone, resulting in unintended conversational responses.

I investigated the interaction between microphone capture and AI audio playback and modified the existing audio processing code to gate microphone input while AI-generated audio was playing.

This prevented the system from treating its own generated speech as new user input.

Working within these shared systems required tracing existing code and dependencies, understanding how interconnected components behaved, and testing modifications to avoid disrupting functionality developed by other team members.

## Character and Dialogue Systems

An important part of the project was making Military Veteran Mike feel like a specific customer rather than a generic game character.

I led the transition from the project's earlier character implementation to a custom MetaHuman version of Mike and integrated his prosthetic arm into the character setup. This required resolving body geometry, clothing, rigging, and visual presentation issues around the prosthesis.

I implemented Oculus Lip Sync and refined facial and body animation behavior for AI-driven spoken responses.

Lip-sync integration involved connecting audio-driven viseme data to MetaHuman facial animation behavior and refining the resulting expressions to improve spoken dialogue presentation.

I also extended existing teammate-developed C++ systems to allow scripted, non-conversational dialogue within the driving scenario to generate spoken responses and support switching between different persona voices.

These contributions connected existing audio and dialogue functionality with character animation and the scripted driving experience.

## Research and Scenario Design

Before scenario implementation, I conducted research to expand upon the Military Veteran Mike archetype and better understand the practical challenges associated with his circumstances.

That research informed the design of **eight potential scenarios** tied to Mike's daily life. Each scenario was developed around situations in which students could observe or experience a challenge and use that experience to identify possible engineering problems worth solving.

Three scenarios were ultimately selected for implementation in the final prototype:

- **Morning Routine**
- **Driving to a Job Interview**
- **Preparing Dinner**

Morning Routine and Driving to a Job Interview were completed, while Preparing Dinner remained partially implemented at the end of the capstone.

My primary scenario-development responsibility was Driving to a Job Interview.


## Testing, Integration, and Deployment

Development required testing individual interactions, complete objective sequences, character and dialogue behavior, and integrated application functionality.

My testing and troubleshooting contributions included:

- VR controller input and vehicle interaction behavior
- Objective progression and instructional HUD functionality
- Scripted dialogue and persona voice switching
- MetaHuman facial animation and Oculus Lip Sync integration
- Audio feedback and microphone capture behavior
- Integration with shared platform functionality
- Windows desktop build testing using Meta Quest through Meta Horizon Link
- Android packaging and standalone Meta Quest compatibility testing

### Standalone Meta Quest Deployment

One significant technical challenge involved retaining MetaHuman character integration, animation, and Oculus Lip Sync in the standalone Meta Quest APK.

Earlier packaging attempts encountered compatibility limitations, and the alternative approach was to revert to an earlier character implementation that lacked lip sync and had limited animation functionality.

I continued investigating the packaging and compatibility issues and successfully produced a standalone Meta Quest APK with the MetaHuman character, animation, and working Oculus Lip Sync.

This build became the team's final standalone APK, preserving the improved character presentation and spoken dialogue behavior within the interview environment.

### Final Build Configurations

The project was delivered in two build configurations:

| Feature | Windows Desktop Build | Standalone Meta Quest APK |
|---|---|---|
| MetaHuman character | Supported | Supported |
| Oculus Lip Sync | Supported | Supported |
| Character animation | Supported | Supported |
| Interactive customer interview | Supported | Supported |
| Driving to a Job Interview scenario | Supported | Unable to load |

The Driving to a Job Interview scenario remained limited to the desktop build due to standalone deployment constraints.

The personal demonstration linked above shows the final Windows desktop build running through Meta Horizon Link, including the customer interview and a complete playthrough of the driving scenario.


## Technical Documentation

As part of the capstone's final delivery, I authored technical reference documents and user-facing guides within the team's shared MkDocs documentation site.

My documentation contributions covered:

- Driving to a Job Interview scenario overview and Blueprint implementation
- Driving to a Job Interview student/user guide
- macOS development setup and platform limitations
- MetaHuman creation and integration
- Oculus Lip Sync plugin integration
- Unreal Engine Android APK packaging for the MetaHuman variant
- Navigation and deployment troubleshooting

The driving scenario developer documentation describes individual Blueprint components, gameplay systems, interaction mechanics, objective progression, dialogue behavior, UI/HUD functionality, and scenario integration.

These documents were intended to support the project sponsor and future capstone development teams by documenting implementation details, platform constraints, usage, deployment considerations, and troubleshooting procedures.

Relevant documentation:

- [Driving Scenario — Developer Guide](https://fse100capstone.github.io/DeVILSona-docs/developer-guide/driving-scenario-overview/#educator-sponsor-guide)
- [Driving Scenario — Student/User Guide](https://fse100capstone.github.io/DeVILSona-docs/user-guide/scenario2-drivingtoajobinterview/#developer-knowledge-base)

## Technologies I Worked With

### Programming and Gameplay Development

- C++
- Unreal Engine 5
- Blueprint Visual Scripting
- Niagara

### VR and Character Integration

- Meta Quest
- MetaHuman
- Oculus Lip Sync
- Autodesk Maya

### Design and Collaboration

- Figma
- Git
- GitHub
- Agile/Scrum
- MkDocs

### Development and Testing Environments

- Visual Studio
- Xcode
- Windows
- macOS
- Meta Horizon Link

## Collaborative Development and Attribution

DeVILSona was developed collaboratively by a three-person Computer Science capstone team.

Development responsibilities were divided among team members, with individual contributions integrated into a shared Unreal Engine project.

We used GitHub for version control and collaborative development, including pull requests and peer reviews before merging changes into the shared codebase.

This portfolio focuses on the components I personally designed, developed, modified, tested, or documented.

The broader application incorporated systems and functionality developed by my teammates. In particular, my C++ contributions involved extending and debugging existing teammate-developed systems rather than independently implementing the underlying conversational AI or real-time audio architecture.

Shared project materials are identified as collaborative work and provide context for my individual contributions within the overall platform.

## Prototype for Future Development

DeVILSona was designed as more than a one-time demonstration.

The original capstone proposal identified 10 customer archetypes that could eventually be represented through immersive experiences. Because developing all 10 within a single capstone cycle was not realistic, our team focused on Military Veteran Mike in enough depth to establish a working technical, interaction, character, and documentation foundation.

The resulting prototype provides a model that future ASU capstone teams can build upon when developing experiences for the remaining customer archetypes.

## Project Evolution

DeVILSona was developed across two semesters.

### Fall 2025

The first semester focused on defining the project direction, developing the initial prototype and system architecture, researching Military Veteran Mike, designing potential scenarios, and establishing the VR, AI, and supporting systems.

My individual work included the initial Figma prototype, customer-archetype research, scenario concept development, and early implementation of the Driving to a Job Interview experience.

![Fall 2025 DeVILSona Poster](assets/Fall-2025-Poster.png)

*Collaborative team poster documenting the first semester of development.*

### Spring 2026

The second semester focused on completing the major VR scenarios, improving character realism and animation, integrating and refining project systems, testing Meta Quest deployment, and preparing the platform for final delivery and future development.

My individual work focused on completing and refining the driving scenario, interactive vehicle systems, objective progression, character integration, C++ system modifications, lip-sync functionality, testing, troubleshooting, and technical documentation.

![Spring 2026 DeVILSona Poster](assets/Final-Spring-2026-Poster.png)

*Collaborative team poster documenting the final capstone project.*

## What I Learned

DeVILSona was my first project using Unreal Engine and required learning unfamiliar development tools, programming workflows, VR interaction systems, and character technologies while contributing to a shared software project.

The project strengthened my experience in:

- end-to-end development of interactive software
- translating user and sponsor requirements into functional experiences
- developing event-driven gameplay and interaction logic using Blueprints
- modifying and debugging existing C++ systems
- integrating independently developed components within a shared codebase
- investigating problems across interconnected gameplay, audio, animation, and UI systems
- testing software across desktop and VR hardware environments
- investigating platform-specific compatibility issues and overcoming Android packaging limitations to preserve character animation and lip-sync functionality in a standalone VR application
- using GitHub pull requests and peer code reviews in collaborative development
- communicating implementation details through technical documentation and user guides

The experience reinforced the importance of understanding existing system behavior before making changes, testing integrated functionality, and balancing user requirements with technical feasibility.

## Source Code

The original source repositories were developed as part of a collaborative university capstone project and are not publicly distributed through this portfolio repository.

This repository is a technical portfolio case study documenting my individual contributions without publishing restricted academic source code or teammate-developed source code.

Links to publicly available project demonstrations, documentation, prototypes, and showcase materials are provided to illustrate the completed experience and the broader collaborative project.

## Team

**DeVILSona — Arizona State University Computer Science Capstone, 2025–2026**

**CSE Team**
- Cristina Hooe
- Sean Cabahug
- Joey Park

**Project Sponsor**
- Alicia Baumann
