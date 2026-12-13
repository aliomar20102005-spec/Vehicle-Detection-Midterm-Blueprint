
# Data Plan

## Data Sources

This project will use publicly available traffic videos
from Pixabay.

### Development Video

https://pixabay.com/videos/car-road-transportation-vehicle-2165/

This video will be used to develop and test the vehicle
detection, tracking, and counting system.

### Unseen Testing Video

https://pixabay.com/videos/road-asphalt-traffic-street-132849/

This video will be used to evaluate the system on
different traffic conditions.

## Estimated Data Size

- Total videos: 2
- Approximately 1,900 video frames
- Data format: MP4
- Data type: Road traffic footage

## Vehicle Labels

The system will detect four vehicle categories:

- Car
- Motorcycle
- Bus
- Truck

## Data Preparation

OpenCV will be used to read video frames and prepare
them for the pretrained YOLOv8n model.

No additional model training is planned.

## Evaluation Plan

Manual vehicle counts will be compared with automated
vehicle counts. Selected video frames will also be
reviewed to measure detection precision and recall.

## Data Storage

The original videos will be downloaded from their
public sources instead of being stored directly
in the GitHub repository.

## Estimated Data Cost

$0
