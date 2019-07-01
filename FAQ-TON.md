## Contents
- [Copperbits](#copperbits)
    - [About source and github repositories](#about-source-and-github-repositories)
- [About TON](#about-ton)
  - [Common](#common)
    - [What about exchanges? I want to buy some Grams now.](#what-about-exchanges-i-want-to-buy-some-grams-now)
    - [What about free grams that can I get? How much can I get from free Gram services?](#what-about-free-grams-thatcan-i-get-how-much-can-i-get-from-free-gram-services)
    - [Will current test Grams be real in the future? Can I use them?](#will-current-test-grams-be-real-in-the-future-can-i-use-them)
  - [Testing and Development](#testing-and-development)
    - [Is https://test.ton.org/download an official resource?](#is-httpstesttonorgdownload-an-official-resource)
    - [Why source code is in two places: https://test.ton.org/downloads and on GitHub?](#why-source-code-is-in-two-places-httpstesttonorgdownloads-and-on-github)
- [Errors and problems](#errors-and-problems)
  - [Errors and problems with TON lite-client](#errors-and-problems-with-ton-lite-client)
    - [Error "dyld: Library not loaded: /usr/local/lib/libgflags.2.dylib"](#error-dyld-library-not-loaded-usrlocalliblibgflags2dylib)
    - [I have only "Start" and "Close" messages when I run a node](#i-have-only-start-and-close-messages-when-i-run-a-node)

***

## Copperbits
#### About source and github repositories
> http://test.ton.org/downloads.html - is the "official"* ton client tarball

> https://github.com/copperbits/TON - community version with added features but sometimes outdated code and releases

> https://github.com/poma/ton-lite-client - unchanged up to date version of tarball but on github. Also fresh binaries and Docker container

> *There is no official statement that ton.org is related to TON network. But this is only one real source of information and code at this moment.

## About TON
### Common
#### What about exchanges? I want to buy some Grams now.
> At the moment there is only (unofficial) test network, the currency in which costs nothing. Buy Grams is impossible before the launch of the official mainnet - beware scam!

#### Will current test Grams be real in the future? Can I use them?
> Test tokens for tests only, they have no real value and will be useless when mainnet will be launched.

### Testing and Development
#### Is https://test.ton.org/download an official resource?
> There is no official statement that ton.org is related to TON network. But we trust it because:

> 1. This is only one real source of information and code at this moment, and there was no denial from official representatives.
> 2. The updates on https://test.ton.org/download.html show the development of the code, so it does not look like a scam.

> So if someone is really paranoid, he shouldn’t download and compile it either.

#### Why source code is in two places: https://test.ton.org/downloads and on GitHub?
> 1.  1. Should I explain to you the difference/benefits of ’git’ repo in front of ’tar.xz’ archive? :wink:
> 2. On GitHub, you can find a bunch of additions like building instructions/docker/ etc. in the pinned README, that devs build around the original source code.

#### What about free grams that can I get? How much can I get from free Gram services?
> You can get as many as wishes.

## Errors and problems
### Errors and problems with TON lite-client
#### Error "dyld: Library not loaded: /usr/local/lib/libgflags.2.dylib"
> just do

> `brew reinstall glog`

> https://github.com/copperbits/TON/issues/7

#### I have only "Start" and "Close" messages when I run a node.
> Your client is outdated. You have to compile it from [source](https://test.ton.org/download.html) manually or download the latest version from [this repo](https://github.com/poma/ton-lite-client/releases/latest).