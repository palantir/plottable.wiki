# v0.44.0

## Features

## API-Breaking Changes
* As per the migration to use the "type" structure, the TimeAxisConfiguration interface has been converted to just be an aliased type of a TimeAxisTierConfiguration array.  Thus the TimeAxisConfiguration no longer has a tierConfiguration parameter that holds the array.

### Typescript API Breaks
* Many "interfaces" have been converted to the more simpler "type" structure using the type aliasing feature introduced in Typescript 1.4 (http://blogs.msdn.com/b/typescript/archive/2015/01/16/announcing-typescript-1-4.aspx), and thus cannot be extended or implemented as an interface would be.

## Other notes

## Upgrade Instructions
* If you were using a TimeAxisConfiguration object to store your tier configurations, they no longer have the configurations stored in a tierConfiguration parameter.  Instead the TimeAxisTierConfigration array is instead itself a TimeAxisConfiguration.

## Future Changes

### Release Song
