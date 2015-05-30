`!Grid`
`Name: Root`
`Columns:`
  `- { Mode: Grow, Size: 1 }`
  `- { Mode: Auto, Size: 1 }`
  `- { Mode: Auto, Size: 1 }`
  `- { Mode: Auto, Size: 1 }`
  `- { Mode: Grow, Size: 1 }`
`Rows:`
  `- { Mode: Grow, Size: 1 }`
`Children:`
  `- !Space`
    `MinWidth: 20`
    `Name: LeftCol`
  `- !Fallback`
    `Children:`
    `- !AspectRatio`
      `Name: LWindow`
      `MinWidth: 20`
      `MaxWidth: 75`
      `PreferredWidth: 100`
  `- !AspectRatio`
    `Name: Door`
    `Ratio: 0.5`
    `MinWidth: 40`
    `MaxWidth: 70`
    `MinHeight: 100`
    `PreferredWidth: 100`
  `- !Fallback`
    `Children:`
     `- !AspectRatio`
       `Name: RWindow`
       `MinWidth: 20`
       `MaxWidth: 75`
       `PreferredWidth: 100`
  `- !Space`
    `MinWidth: 20`
    `Name: RightCol`
