## Summary
PMVC use [dotenv plugin](https://github.com/pmvc-plugin/dotenv) for config system.

## How to use.
1. create a file such as .evn.pmvc and put it in your root.

2. init dotenv plugin \PMVC\plug('dotenv', [['./.env.pmvc']]);

3. use \PMVC\getOption('key') to extract your config.

4. .evn.pmvc sample
   * https://github.com/pmvc/react-pmvc/blob/master/.env.sample
