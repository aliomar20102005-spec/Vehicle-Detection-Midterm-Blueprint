
# AI-Powered Vehicle Detection and Counting System

## Student Information
- Name: Ali Abed
- Course: ITAI 1378 - Computer Vision and AI
- Assignment: Midterm Project - The Blueprint
- Project Tier: Tier 1

## Tier Selection

I selected Tier 1 because the project uses a pretrained computer vision model with custom vehicle tracking and counting logic without requiring additional model training.

## Problem Statement

Manually counting vehicles on roads can be time-consuming and inaccurate. Transportation departments and traffic engineers need reliable traffic information to improve traffic management and roadway planning. This project aims to automate vehicle counting using computer vision.

## Solution Overview

The proposed system will detect, track, and count vehicles in traffic videos using artificial intelligence. The application will identify different vehicle types and generate a summary of vehicle counts.

### System Workflow

Traffic Video → YOLOv8 Detection → Vehicle Tracking → Line Crossing → Vehicle Count → Results

## Technical Approach

- Computer Vision Technique: Object Detection and Tracking
- Model: YOLOv8n
- Framework: Ultralytics
- Tracking Algorithm: ByteTrack
- Programming Language: Python
- Video Processing: OpenCV
- Development Environment: Google Colab
- Data Analysis: Pandas and Matplotlib

YOLOv8n was selected because it is lightweight, fast, and capable of detecting common vehicle types using pretrained weights.

## Data Plan

The project will use publicly available traffic videos from Pixabay.

### Data Sources

- https://pixabay.com/videos/car-road-transportation-vehicle-2165/
- https://pixabay.com/videos/road-asphalt-traffic-street-132849/

### Estimated Data Size

- Two traffic videos
- Approximately 1,900 video frames in total
- One video for development and initial testing
- One unseen video for additional evaluation

### Vehicle Labels

- Car
- Motorcycle
- Bus
- Truck

The pretrained model already supports these vehicle categories. Manual counting and selected frame annotations will be used to evaluate the system.

## Success Metrics

| Metric | Target |
|---|---|
| Vehicle Counting Agreement (Primary) | At least 85% |
| Processing Speed (Secondary) | At least 10 FPS |
| Detection Precision | At least 85% |
| Detection Recall | At least 80% |

The automated vehicle counts will be compared with manual counts to evaluate system performance.

## Milestone Plan

| Phase | Goal | Timeline |
|---|---|---|
| Blueprint | Complete project proposal | Week 10 |
| First Working Demo | Run pretrained YOLOv8 on sample data | Week 11 |
| Make It Yours | Implement vehicle tracking and counting | Weeks 12-13 |
| Improve and Measure | Evaluate performance and improve results | Week 14 |
| Package and Present | Prepare final documentation and demonstration | Week 15 |

## Risks and Backup Plans

### Risk 1: Missed Vehicle Detections

Vehicles may be missed because of distance, poor lighting, or overlapping objects.

Plan B: Adjust the detection confidence threshold and counting line position.

### Risk 2: Limited Computing Resources

Google Colab may have limited GPU availability, resulting in slower video processing.

Plan B: Use the lightweight YOLOv8n model, shorter videos, or reduced video resolution.

## Resources and Estimated Cost

- Google Colab: Free
- Python: Free
- YOLOv8n: Free for this educational project
- OpenCV: Free
- Pixabay Traffic Videos: Free
- GitHub: Free

Estimated Total Cost: $0

## AI Usage

ChatGPT was used to assist with project planning, technical explanations, and documentation.

Additional information will be documented in:

[AI Usage Log](docs/AI_usage_log.md)

## Project Documentation

- [Data Plan](data/README.md)
- [Proposal Slides](docs/proposal.pdf)

## Blueprint Note

This document is a retrospective project proposal prepared after the final project was developed. It describes the intended approach and success targets rather than claiming prior approval or submission.
