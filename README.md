# Roadway perception and hazard awareness

**Nicholas Rivera · Engineering Analyst, AI Business Group · Sigma International**

I worked on a roadway perception prototype combining object detection with a CARLA-based sector-risk pipeline for driver awareness and hazard assessment.

> This overview is based on the project description and results on my resume. The diagram is an illustration; original project code, model weights, data, and simulation footage are not included.

```mermaid
flowchart LR
    A[Traffic datasets] --> B[Clean and standardize labels]
    B --> C[Train YOLO detector]
    C --> D[Detect road users]
    D --> E[Simulated sector risk]
```

## Dataset and model

I cleaned and combined nine traffic datasets containing roughly 37,000 images, mapping labels to five classes: pedestrians, cyclists, cars, trucks, and motorcycles. I trained and fine-tuned YOLO models on GPU infrastructure and validated performance using real-world traffic videos.

| Evaluation reported on my resume | Result |
| --- | --- |
| mAP50 | 76.2% |
| mAP50–95 | 50.5% |

mAP summarizes precision and recall across classes at specified overlap thresholds. These results do not mean the model detects 76.2% of hazards in every situation.

## Simulation

The CARLA-based pipeline connected perception with a sector-based view of potential road hazards. The objective was to make detections useful for driver awareness, not just draw bounding boxes.

**Tools:** Python, PyTorch, YOLO/Ultralytics, CARLA.
