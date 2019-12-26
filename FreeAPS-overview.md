You can find [Ivalkou](https://t.me/Ivalkou)'s branch here: [https://github.com/ivalkou/LoopWorkspace/](https://github.com/ivalkou/LoopWorkspace/)
The build procedure shouldn't differ from [Loop Workspaces](https://loopkit.github.io/loopdocs/build/loopworkspace/)' one

Also consider joining our Telegram group: [Loop/FreeAPS. Help and discussion](https://t.me/LoopAPSEng) 
and sign up for our Telegram channel (bilingual): [FreeAPS News](https://t.me/FreeAPSNews)

Definitely read the docs: [Loop docs](https://loopkit.github.io/loopdocs)
Also be sure to check Looptips, though some of them are different for Microbolusing: [Loop tips](https://kdisimone.github.io/looptips/)

Four main differences in **Ivalkou**'s branch are:
- It only supports iOS 13+ (due to the usage of iOS 13 features)
- It uses adaptive non-linear carbs model (I'll add a link to the description later)
- It has an additional BG source called Nightscrout CGM (used to retrieve data directly from Nightscout [online only] and local apps that support the same API like Spike [can be used offline]
- And the main thing: microboluses.

Microboluses use internal Loop system to suggest boluses when basal change is not enough, but it forces a part of that dosage in the beginning of every loop. Be sure that you settings are correct because this system is more sensitive to mistakes than the original one. Also, microboluses are a lot more sensitive to BG sensor noise, so definitely keep that in mind

For microbolusing to work, be sure that the allowed basal increase is as minimal as possible (difference between basal delivery limit and current basal rate). The less it is, the harsher microboluses get

The part of the dosage is also configurable. By default it is set to 50%. That means that if Loops suggests a bolus of 1 unit of insulin at the beginning of the loop, 0.5 units will be implemented automatically.
You can increase and decrease this setting to make microboluses more aggressive.

Maximal microbolus amount is set in basal minutes. This value determines the amount of basal insulin from your current profile for the given number of minutes (not TBR). For example, if the basal rate is 1 unit/hour, the 60 basal minutes amount is 1 unit. Basal minutes are also used in other artificial pancreas system (like OpenAPS or AndroidAPS), that's why they are used in Microbolus configuration. You can also choose not to limit the microbolus amount.

Microbolusing limits can be set separately to the situations when COB is 0 and when it's more that 0

Microboluses safe mode can be set to one of three options:
- _Disabled_ - no additional limits
- _Limited_ - microboluses are limited to 30 basal minutes (additionaly to your microboluses limit) when the BG is predicted to fall in 15 minutes
- _Enabled_ - microboluses will not be enacted when BG is predicted to fall

You can always turn Microbolusing off and be left with current Dev branch only (plus the new CGM) and we encourage you to do so at first