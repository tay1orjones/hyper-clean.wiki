# Commit Validation

Commit messages are used by `semantic-realease` to determine how to appropraitely bump version numbers for every push.

Commit messages are required to be in a specific format:  

#### `:emoji_tag: short descriptive message, close #45`

Every aspect is required, except for the `close` delimiter which is optional.

Emojis have semantic semver meaning as well. The following are allowed:

Major (breaking)  
- :boom: `:boom:`

Minor (feature) 
- :sparkles: `:sparkles:` (feat)
- :bug: `:bug:` (fix)
- :zap: `:zap:` (perf)  

Patch  
- :memo: `:memo:` (docs)
- :blue_heart: `:blue_heart:` (chore)
- :art: `:art:` (style)
- :hammer: `:hammer:` (refactor)
- :white_check_mark: `:white_check_mark:` (test)
