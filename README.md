# Timeliner
generate event timelines

A simple Perl utility to generate event timelines based on a target date and an offset datafile.

## Usage

Run the script by providing a target date in the format "dd/mm/yyyy".

```bash
./Timeliner 25/12/2026

```

By default, the script looks for a data file named `./Timeliner.data` in the current working directory. To specify a custom data file, pass its path as the second argument:

```bash
./Timeliner 25/12/2026 /path/to/custom.data

```

## Data File Format

The template file should contain one task per line. Each valid line consists of a day offset (positive or negative integer) followed by whitespace and the task description.

Empty lines and lines beginning with `#` are ignored.

### Example

```text
# Pre-production
-30  Book the venue
-15  Finalise script and sheet music

# Show day and wrap-up
0    Opening night
1    Post-show review

```

## Requirements

* Perl 5
* `DateTime` module from CPAN


