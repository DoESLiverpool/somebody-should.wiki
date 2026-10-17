All portable devices (so anything with a mains plug on it) should be PAT tested before being used.  We have the PAT testing kit and a number of members of the community can test a device for you.  Ask anyone from this list if you've got a device which needs testing:

* Russ Cottier
* Adrian McEwen
* Paul Geering
* Mike Gorman
* Andy Green
* JR Peterson
* Michael Dales
* Assim Alexander

The results of the PAT testing are recorded in https://docs.google.com/spreadsheets/d/1TUdTJlK5FCumf9jfq-RXyQ1-jTulLGPEBmIIyPqTHUA/edit?usp=sharing

## Helping Out With PAT Testing

More people to help out with this would be great!  You don't need a specific electrical qualification, it needs to be done by a "competent person".  Ask one of the current test team if you've got any questions.

1. Take the online test at https://www.onlinepattestingcourse.co.uk/
1. Take a screenshot of the pass screen
1. Email it to hello@doesliverpool.com so we've got a record of you having passed

## Additional Notes

Devices should be tested and results logged in the spreadsheet.  If a device fails, raise a new issue and record the number in the appropriate column.

### Asset Labels

We have a pack of asset labels, kept in a white padded envelope next to the PAT tester.  When devices are tested, we put an asset label onto the device, as the `Device ID`.  (We've reserved enough labels for the devices tested before we got them, so `<old ID number>` -> `D/0<ID number>`.  Any new devices should have an ID higher than `D/0600`)

They'll still get a PAT test pass/fail sticker, but the asset labels should mitigate against the PAT test label fading or coming off.

### Colour-coded Tags

For an easy way to check when something was tested we're adding colour-coded cable ties to any mains lead on a device.  For IEC leads this can replace a "pass" PAT test sticker, as they're liable to fall off anyway and we'll have an asset label to refer to the test results.

The colour changes each year, so we can tell which should and shouldn't be in use at a glance.

| Year  | Colour |
|-------|--------|
| 2025  | Purple |
| 2026  | Yellow |

The ties, and a flush cutter, are kept in a cardboard box next to the PAT tester

### Leakage Current

Some devices show up as a failure on the PAT tester due to leakage current.  *Some* times that could still be a pass.  This was investigated during [issue #1641](https://github.com/DoESLiverpool/somebody-should/issues/1641).  From [this summary](https://github.com/DoESLiverpool/somebody-should/issues/1641#issuecomment-1029341808):
> In particular, https://www.pat-testing-training.net/articles/iet-code-of-practice-5th-edition.php which goes into the leakage limits in more detail. From that, even in the 4th edition the 0.75mA limit for leakage current is only for "handheld and portable", whereas there was a 3.5mA limit for "Class I IT, Movable, Stationary & Fixed". I think the laser-cutters would come under that latter category. In the 5th edition all of the limits have been increased to 5mA.
> 
> So from my reading of that, we're a way below the 4th edition limit even for Sophia's 2.36mA leakage (see https://github.com/DoESLiverpool/somebody-should/issues/1643) and below the 5th edition limit of 5mA for all devices.

### Extension Leads

For recording extension leads I've taken the worst value from any of the sockets as the one for the (rather than log each one).

### Sonoff Devices

The testing process for Sonoffs is:
1. For the visual inspection, ensure that:
   * the device is secured to a fixed location rather than flapping around in the breeze. 
   * there is no weight suspended just on the cables
2. Test as an extension for RPE (which should be low) and Rinsulation (which should be high) and it must fail on the polarity test (because the live connection will be disconnected).  If the polarity test passes, that will be a FAIL for the Sonoff.
3. Test as a Class II device

### PAT Testing Workshop

In July 2026, Mike Gorman presented two workshops on an Introduction to PAT Testing. The presentation from these workshops is linked below.

[PAT Testing Workshop 25JUL2026.odp
](https://github.com/DoESLiverpool/somewhere-safe/blob/master/events/PAT%20Testing%20Workshop%2025JUL2026.odp)