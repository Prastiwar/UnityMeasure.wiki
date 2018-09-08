Welcome to the UnityMeasure wiki!<br>
Available Methods:
## TPMeasure:
```cs
/// Call action and return measurement results
public static TPMeasurement Measure(string resultMessage, Action action){}

/// Repeat Measure(..)
public static TPMeasurement MeasureRepeat(int actionRepeat, string resultMessage, Action action){}

/// Repeat measurement and calculate average results
public static TPMeasurement MeasureAverage(int actionRepeat, string resultMessage, Action action){}

/// Repeat MeasureAverage(..) 
public static TPMeasurement MeasureAverageRepeat(int averageRepeat, int actionRepeat, string resultMessage, Action action){}

/// Profile action in Unity's profiler
public static void Profile(string sampleName, Action action){}

/// Repeat Profile(..)
public static void ProfileRepeat(int actionRepeat, string sampleName, Action action){}

/// Resets and starts StopWatch
public static void Play(){}

/// Stops StopWatch returning results and start new one
public static TPMeasurement Restart(string message = null){}

/// Stops StopWatch returning results </summary>
public static TPMeasurement Stop(string message = null){}
```

## TPTestScript:
```cs
protected virtual Action[] GetActionsToMeasure() { }
protected virtual void OnAwakened() { }
protected virtual void OnStarted() { }
protected virtual void OnUpdate() { }
protected virtual void UpdateProfile() { }

/// Empty void method
public void Void() { }

/// Empty void method taking object as parameter
public void Void(object obj) { }

/// Iterate over GetMeasureActions() and shows their results with TPMeasure.MeasureAverageRepeat(RepeatAverageLength, RepeatLength, MeasureNames[i])
protected void MeasureAverageRepeat(){}

/// Iterate over GetMeasureActions() and shows their results with TPMeasure.MeasureAverage(MeasureNames[i])
protected void MeasureAverage(){}

/// Iterate over GetMeasureActions() and shows their results with TPMeasure.Measure(MeasureNames[i])
protected void Measure(){}

/// Iterate over GetMeasureActions() and shows their results with TPMeasure.MeasureRepeat(RepeatLength, MeasureNames[i])
protected void MeasureRepeat(){}
```