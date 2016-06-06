_The following is a quick introduction. For a more comprehensive guide, see [How to Make Your Own OCHamcrest Matcher for Powerful Asserts](http://qualitycoding.org/custom-ochamcrest-matcher/)._

OCHamcrest comes bundled with lots of useful matchers, but you'll probably find that you need to
create your own from time to time to fit your testing needs.
This commonly occurs when you find a fragment of code that tests the same set of properties over
and over again (and in different tests), and you want to bundle the fragment into a single assertion.
By writing your own matcher you'll eliminate code duplication and make your tests more readable!

Let's write our own matcher for testing if a calendar date falls on a Saturday. This is the test
we want to write:

```obj-c
- (void)testDateIsOnASaturday
{
    NSCalendarDate* date = [NSCalendarDate dateWithString:@"26 Apr 2008" calendarFormat:@"%d %b %Y"];
    assertThat(date, is(onASaturday()))
}
```

Here's the interface:

```obj-c
#import <OCHamcrest/HCBaseMatcher.h>

// Matches dates that fall on a given day of the week.
@interface IsGivenDayOfWeek : HCBaseMatcher

@property (nonatomic, readonly, assign) NSInteger dayOfWeek;  // Sunday is 0, Saturday is 6

- (instancetype)initWithDayOfWeek:(NSInteger)dayOfWeek;

@end


// Factory function to generate Saturday matcher.
FOUNDATION_EXPORT id onASaturday();
```

The interface consists of two parts: a class definition, and a factory function (with C binding).
Here's what the implementation looks like:

```obj-c
#import "IsGivenDayOfWeek.h"

static NSString* const dayAsString[] =
        { @"Sunday", @"Monday", @"Tuesday", @"Wednesday", @"Thursday", @"Friday", @"Saturday" };

@implementation IsGivenDayOfWeek

- (instancetype)initWithDayOfWeek:(NSInteger)dayOfWeek
{
    self = [super init];
    if (self)
        _dayOfWeek = dayOfWeek;
    return self;
}

// Test whether item matches.
- (BOOL)matches:(id)item
{
    if (![item respondsToSelector:@selector(dayOfWeek)])
        return NO;

    return [item dayOfWeek] == self.dayOfWeek;
}

// Describe the matcher.
- (void)describeTo:(id <HCDescription>)description
{
    [[description appendText:@"calendar date falling on "] appendText:dayAsString[self.dayOfWeek]];
}

@end


id onASaturday()
{
    return [[IsGivenDayOfWeek alloc] initWithDayOfWeek:6];
}
```

For our Matcher implementation we implement the `-matches:` method (which calls
`-dayOfWeek `after confirming that the argument has such a method) and the
`-describe_to:` method (which is used to produce a failure message when a test fails).
Here's an example of failure:

```obj-c
NSCalendarDate* date = [NSCalendarDate dateWithString:@"06 Apr 2008" calendarFormat:@"%d %b %Y"];
assertThat(date, is(onASaturday()));
```

fails with the message

    Expected calendar date falling on Saturday, but was <06 Apr 2008>

and Xcode shows it as a test error. Clicking the error message takes you to the assertion that
failed.

Even though the `onASaturday` function creates a new matcher each time it is called, you should
not assume this is the only usage pattern for your matcher. Therefore you should make sure your
matcher is stateless, so a single instance can be reused between matches.