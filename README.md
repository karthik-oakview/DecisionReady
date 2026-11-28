# DecisionReady – AI Emergency Coach

DecisionReady is a mobile application I developed to help people in South Carolina better prepare for severe weather and other emergencies. It combines weather information, emergency alerts, rule-based assessments, and AI guidance to help users understand potential hazards and prepare based on their individual circumstances.

Developed in Grade 11 and submitted to the 2026 Congressional App Challenge.

## Demo Video

[Watch the DecisionReady application demo on YouTube](https://www.youtube.com/watch?v=Dpqq_G_3e1s)

For the best viewing experience, select 1080p HD in the YouTube video settings.

## Problem and Motivation

Emergency information is often general, but not everyone faces the same situation. Someone without a car, a family with children, or a visitor unfamiliar with the area may need different preparedness guidance.

I wanted to develop an app that takes these differences into account instead of giving everyone the same recommendations.

## Key Features

- **Location-Based Information:** Displays weather and emergency information for the selected location.
- **Weather Hazard Detection:** Uses programmed rules to identify potential weather hazards.
- **Emergency Alerts:** Displays available National Weather Service alerts.
- **Readiness Assessment:** Calculates a rule-based preparedness score.
- **AI Emergency Coach:** Explains the assessment and suggests preparedness steps.
- **Personalized Action Plan:** Provides a checklist based on the emergency and personal circumstances.
- **What-If Explorer:** Allows users to explore how their action plan changes when their circumstances change.
- **Emergency Kit Checklist:** Suggests supplies based on the situation.
- **Emergency Resource Map:** Displays nearby mapped emergency facilities.
- **Interactive AI Chat:** Allows users to ask follow-up questions.
- **Demonstration Mode:** Allows users to explore fictional emergency scenarios using preloaded data.

## System Architecture

![DecisionReady System Architecture](images/system-architecture.png)

The application separates hazard detection, readiness assessment, and AI-generated guidance.

### Rule-Based Threat Engine

Uses weather conditions, forecasts, and emergency alerts to identify potential hazards, assess risk, and determine a recommended response level.

### Rule-Based Readiness Engine

Calculates a separate preparedness score using the assessed risk and personal circumstances, such as transportation availability, children in the household, and visitor status.

### AI Emergency Coach

Uses OpenAI GPT-4.1 mini to explain assessment results, suggest preparedness steps, and answer follow-up questions.

The AI does not directly calculate the hazard risk or readiness score. These assessments are handled by programmed rules.

### Emergency Resource Mapping

Uses React Native Maps and the OpenStreetMap Overpass API to display nearby emergency resources. Demonstration mode uses preloaded map information.

## Technologies Used

| Technology | Purpose |
|---|---|
| React Native | Mobile application development |
| Expo | Development and testing |
| JavaScript | Application logic |
| React Navigation | Screen navigation |
| OpenAI GPT-4.1 mini | AI guidance and interactive chat |
| National Weather Service API | Emergency weather alerts |
| wttr.in | Weather conditions and forecasts |
| React Native Maps | Interactive resource maps |
| OpenStreetMap Overpass API | Nearby emergency resource information |

## Application Screenshots

| Welcome | Home | Results | Emergency Plan | Emergency Kit | Emergency Map | 
|---|---|---|---|---|---|
| ![Welcome](images/DecisionReadyWelcome.png) | ![Home](images/DecisionReadyHome.png) | ![Results](images/DecisionReadyResults.png) | ![Emergency Plan](images/DecisionReadyEmergencyplan.png) |![Emergency Kit](images/DecisionReadyEmergencykit.png) |![Emergency Map](images/DecisionReadyEmergencymap.png) |

Screenshots may include fictional emergency scenarios used for demonstration.

## What Makes DecisionReady Different?

I designed DecisionReady to separate the severity of an emergency from a person's individual circumstances.

For example, not having a car does not make a flood more severe, but it can change how someone needs to prepare.

By combining rule-based hazard detection, personalized readiness assessments, and AI explanations, the app helps users understand how their circumstances affect their preparedness.

## My Contribution

- Designed and developed the mobile application.
- Built the user interface and navigation.
- Integrated weather information and emergency alerts.
- Developed rule-based hazard detection and readiness scoring.
- Integrated OpenAI for preparedness guidance and follow-up questions.
- Developed personalized action plans and emergency kit checklists.
- Implemented the What-If Explorer.
- Integrated emergency resource mapping.
- Added demonstration mode with fictional emergency scenarios.

## Challenges and Limitations

- Weather information and emergency alerts depend on external data sources.
- AI-generated guidance may not always be accurate.
- The readiness score is based on programmed rules and is not a validated safety measurement.
- Mapped emergency facilities are not verified for current availability or route safety.
- Demonstration scenarios use fictional emergency conditions.

## Future Improvements

- Improve hazard detection and readiness assessment.
- Test the application across more emergency scenarios.
- Improve accessibility and usability.
- Explore support for additional locations.
- Evaluate the accuracy and reliability of AI-generated guidance.

## Competition Submission

Submitted to the 2026 Congressional App Challenge.

## Disclaimer

DecisionReady is an educational emergency preparedness prototype. It is not a replacement for official emergency alerts, instructions, or emergency services. Users should always follow guidance from local authorities and official emergency management agencies.
