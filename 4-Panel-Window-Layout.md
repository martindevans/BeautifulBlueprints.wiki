## YAML

```
!AspectRatio
Name: Window
Ratio: 1.2
MinRatio: 1
MaxRatio: 1.5
MinWidth: 40
MaxWidth: 200
MinHeight: 40
MaxHeight: 200
Children:
  - !Repeat
    Orientation: Vertical
    Repeats: 2
    Children:
      - !Repeat
        Orientation: Horizontal
        Repeats: 2
        Children:
          - !Margin
            Left: { Min: 2 }
            Right: { Min: 2 }
            Top: { Min: 2 }
            Bottom: { Min: 2 }
            Children:
              - !Path
                Path: M-1,-1 v2 h2 v-2 z
                Fill: 1
```

## JSON

```
!AspectRatio {
    "Name": "Window",
    "Ratio": 1.2,
    "MinRatio": 1,
    "MaxRatio": 1.5,
    "MinWidth": 40,
    "MaxWidth": 200,
    "MinHeight": 40,
    "MaxHeight": 200,
    "Children": [
        !Repeat {
            "Orientation": "Vertical",
            "Repeats": 2,
            "Children": [
                !Repeat {
                    "Orientation": "Horizontal",
                    "Repeats": 2,
                    "Children": [
                        !Margin {
                            "Left": { "Min": 2 },
                            "Right": { "Min": 2 },
                            "Top": { "Min": 2 },
                            "Bottom": { "Min": 2 },
                            "Children": [ !Path { "Path": "M-1,-1 v2 h2 v-2 z", "Fill": 1 } ]
                        }
                    ]
                }
            ]
        }
    ]
}
```