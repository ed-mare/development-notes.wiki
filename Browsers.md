## Marketshare

- [StatCounter - Browser, OS, Search, Resolution, Device, Mobile market shares](http://gs.statcounter.com/#all-browser-ww-monthly-201612-201612-bar)
- [Wikipedia - Browser Version, Mobile v.s. Laptop, Historical Data](https://en.wikipedia.org/wiki/Usage_share_of_web_browsers)
- [Net Marketshare Browser Version](https://netmarketshare.com/?options=%7B%22filter%22%3A%7B%7D%2C%22dateLabel%22%3A%22Trend%22%2C%22attributes%22%3A%22share%22%2C%22group%22%3A%22browser%2CbrowserVersion%22%2C%22sort%22%3A%7B%22share%22%3A-1%7D%2C%22id%22%3A%22browsersDesktop%22%2C%22dateInterval%22%3A%22Monthly%22%2C%22dateStart%22%3A%222017-01%22%2C%22dateEnd%22%3A%222017-12%22%2C%22segments%22%3A%22-1000%22%7D)
- [Net Marketshare Browser Version + Platform Version](https://netmarketshare.com/?options=%7B%22filter%22%3A%7B%7D%2C%22dateLabel%22%3A%22Trend%22%2C%22attributes%22%3A%22share%22%2C%22group%22%3A%22browser%2CplatformVersion%2CbrowserVersion%22%2C%22sort%22%3A%7B%22share%22%3A-1%7D%2C%22id%22%3A%22browsersDesktop%22%2C%22dateInterval%22%3A%22Monthly%22%2C%22dateStart%22%3A%222017-01%22%2C%22dateEnd%22%3A%222017-12%22%2C%22segments%22%3A%22-1000%22%7D)
- https://www.w3counter.com/trends

## Features

- [CanIUse](http://caniuse.com) - Support of front-end web technologies on desktop and mobile web: browsers.
- [HTML5Please](https://html5please.com/) - Look up HTML5, CSS3, etc features, know if they are ready for use, and if so find out how you should use them – with polyfills, fallbacks or as they are
- [ECMAScript Compatibility Table](https://kangax.github.io/compat-table/es6/)
- [BrowserScope](http://www.browserscope.org/?category=network&v=top) - network (i.e., max connections)  and security features of browsers.

## Tools 

* [Adding to Chrome's Emulated Devices](https://www.danhendricks.com/2018/04/adding-iphone-galaxy-chrome-mobile-emulated-devices/)

## Testing

### Modern IE

- https://developer.microsoft.com/en-us/microsoft-edge/

**Revised** 

- Download MS VirtualBox from [https://developer.microsoft.com/en-us/microsoft-edge/tools/vms/](https://developer.microsoft.com/en-us/microsoft-edge/tools/vms/)

- Import it directly into VirtualBox. The password is "Passw0rd!" 
for free VMs. The Windows 10 box includes both Edge and IE11. 

- Configure Network to NAT.

- Give it 1 - 2.5 GB of memory.

**Original**

1. Download free Vagrant/VirtualBoxes for different versions of IE. They only last
90 days or so.

2. Unarchive with Unarchiver app or try <code>ditto -xk '<file>' ./</code>. It
should extract a <code>.box</code> file, i.e., <code>IE11-Win81.box</code>. There
is a directory <code>modern_ie</code> under the <code>vagrant</code> directory -
create a subdirectory there for a new profile.

3. Create a Vagrant file like so:

```ruby
# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  # Box downloaded from https://developer.microsoft.com/en-us/microsoft-edge/tools/vms/. Box
  # was unpacked with the Unarchiver (tar xzvf might work as well).
  config.vm.box_url = "./<name of box>.box"

  # Vagrant wants to ssh into the VM, but these VMs don't have ssh
  # installed. Just let it timeout quickly.
  config.vm.boot_timeout = 30

  config.vm.provider "virtualbox" do |vb|
     vb.gui = true
  end
end
```

4. Once a box is created, it can be opened directly in VirtualBox or with Vagrant.
5. To replace a vagrant box with new one: Download new box, run vagrant destroy and then vagrant up.