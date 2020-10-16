## BGZ WoS file access
BGZ is a compressed format that is seekable.

## Reading WoS data in BGZ
Please use the code and guide from:

https://github.com/filipinascimento/WOS

## File location:
WOS data:

`/gpfs/sciencegenome/WoS-disambiguation/WOSData.bgz`

UID dictionary (to be used for random access):

`/gpfs/sciencegenome/WoS-disambiguation/UID2Positions.bgz`

Random access is much faster if you copy the data to a local disk.