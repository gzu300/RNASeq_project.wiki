## Flexbar

Trims the reads:
- trim off the adaptor sequences by semi-global alignment with reads
 - set minimal number of aligned bp
 - trim from right or left of the read. 'Right' means when minimal number of bp aligned between reads and adaptor sequence. If 5' is on the left of the read, trim off all the bp from match till the end of read.
 - trim off fixed number of bp from either/both end of the read.
 - trim off by Phred score threshold.

Manual: [Flexbar](https://github.com/seqan/flexbar/wiki/Manual#filtering-and-trimming)