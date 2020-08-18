# Mozill Firefox with Bergamot Integration

## [How to enable the translation UI in Firefox](https://www.zdnet.com/article/firefox-to-get-page-translation-feature-like-chrome/)
   - go to about:config in the URL field
   - set browser.translation.ui.show to true
   - set browser.translation.detectLanguage and browser.translation.detectLanguage  to true

## Build Instructions
Follow these: https://firefox-source-docs.mozilla.org/setup/linux_build.html
### Ubuntu 16.04
Works with 
```
./mach bootstrap
echo "export CC=${HOME}/.mozbuild/clang/bin/clang" > mozconfig
echo "export CXX=${HOME}/.mozbuild/clang/bin/clang++" >> mozconfig
./mach build
./mach run
```

### Arch Linux (report from Nick)
> Personally, I had to disable sandboxing when compiling, because of some access violation. This was done by adding `ac_add_options --disable-sandbox` to the compilation config.
> 
>I also had to change some `size_t` to `std::size_t` to make my newer compiler happy.

## MTS Port
Firefox uses `8787` for inbound and `8788` for outbound. For reference: https://github.com/browsermt/firefox/blob/523446b472606115abde1f8461db39964e878a31/browser/components/translation/BergamotTranslator.jsm#L33