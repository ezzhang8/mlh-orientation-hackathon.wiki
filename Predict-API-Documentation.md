# POST https://hf.space/embed/RaymondDashWu/mlh_hackathon_sum22/+/api/predict/
This interface takes in 1 input(s) and returns 1 output(s).

Example request body:
```
{

    "data": [ "data:image/png;base64,SGVsbG8sIFdvcmxkIQ=="]
 ]

}
```

Example response:
```
{
    "data": [
        {
            "label": "smooth",
            "confidences": [
                {
                    "label": "smooth",
                    "confidence": 0.6057366132736206
                },
                {
                    "label": "pothole",
                    "confidence": 0.394263356924057
                }
            ]
        }
    ],
    "duration": 0.05463671684265137,
    "average_duration": 0.05780260496898506
}
```

View more documentation at: https://hf.space/embed/RaymondDashWu/mlh_hackathon_sum22/api