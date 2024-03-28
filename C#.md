Q) **Explain the difference between managed and unmanaged code in .NET.** <br>
Answer: Managed code is executed by the CLR, which provides services like garbage collection, exception handling, and type safety. Unmanaged code is executed directly by the OS and doesn’t receive these services.

Q) **Describe the garbage collection process in .NET.** <br>
Answer: Garbage collection in .NET is a process managed by the CLR that automatically releases memory allocated to objects that are no longer in use.

Q) **What is the Global Assembly Cache (GAC) and how does it work?** <br>
Answer: The GAC is a machine-wide cache where shared .NET assemblies are stored for use by multiple applications. It helps avoid conflicts and provides version management.

Q) **How do you implement thread synchronization in C#?** <br>
Answer: Thread synchronization in C# can be implemented using various constructs like lock, Monitor, Mutex, Semaphore, and AutoResetEvent or ManualResetEvent.

Q) **What are delegates in C#, and how are they used?** <br>
Answer: Delegates are type-safe function pointers in C# that allow methods to be passed as parameters. They are used to implement event handling and callback methods.

Q) **Explain the concept of LINQ and its advantages.** <br>
Answer: LINQ (Language Integrated Query) allows querying of data using a consistent, readable syntax in C#. It provides the advantage of compile-time syntax checking and IntelliSense support in IDEs.

Q)**What is the difference between IEnumerable and IQueryable?** <br>
Answer: IEnumerable is used for in-memory collection queries, while IQueryable is used for out-of-memory (like databases) queries, allowing for SQL-like query optimization.

Q) **How do you handle exceptions in a multi-threaded environment?** <br>
Answer: In a multi-threaded environment, exceptions can be handled using try-catch blocks within each thread, or by using a global exception handler like AppDomain.UnhandledException.

Q) **What are extension methods, and how do you use them?** <br>
Answer: Extension methods allow adding new methods to existing types without modifying the original type. They are static methods called as if they were instance methods on the extended type.

Q) **Can you explain the concept of async/await and its benefits?** <br>
Answer: Async/await is used to write asynchronous code that appears synchronous. It helps in writing non-blocking code that can improve the responsiveness of applications.

Q) **Discuss the use of attributes in C#.** <br>
Answer: Attributes provide a powerful method of associating declarative information with code elements in C#. They are used for metadata, such as marking methods with web service capabilities.

Q) **What is reflection, and why is it useful?** 
Answer: Reflection is the ability of a program to inspect and modify its own structure and behavior at runtime. It’s useful for tasks like browsing and invoking methods dynamically.

Q) **Explain the concept of covariance and contravariance in C#.** <br>
Answer: Covariance and contravariance enable implicit reference conversion for array types, delegate types, and generic type arguments. Covariance preserves assignment compatibility, while contravariance reverses it.

Q) **What is the yield keyword used for in C#?** <br>
Answer: The yield keyword is used in iterator blocks to provide a value to the enumerator object or to signal the end of iteration.

Q) **How does the using statement benefit resource management in C#?** <br>
Answer: The using statement ensures that the object disposes of its resources as soon as the code block is exited, even if an exception occurs.

Q) **What are anonymous types, and how are they used?** <br>
Answer: Anonymous types allow the creation of objects without defining a class. They are typically used in select queries with LINQ to store result sets.

Q) **Describe the role of the dynamic keyword in C#.** <br>
Answer: The dynamic keyword allows operations to bypass compile-time type checking and resolve type at runtime. It’s useful when interacting with COM objects, dynamic APIs, or reflection.

Q) **What is the purpose of the checked and unchecked keywords?** <br> 
Answer: The checked keyword forces arithmetic operations to throw an exception on overflow, while unchecked allows operations to proceed without exception.

Q) **How do you implement dependency injection in C#?** <br>
Answer: Dependency injection can be implemented using constructor injection, property injection, or method injection. It’s often facilitated by frameworks like ASP.NET Core’s built-in DI container.

Q) **What is the Entity Framework, and how does it work?** <br>
Answer: Entity Framework is an ORM that enables developers to work with databases using .NET objects. It eliminates the need for most data-access code that developers usually need to write.

Q) **How can you group a list of employees by their department using LINQ and then print out each group?** <br>
Answer: Use the GroupBy method to group employees and then iterate over each group.
```
var employeeGroups = employees.GroupBy(e => e.Department);
foreach (var group in employeeGroups)
{
    Console.WriteLine($"Department: {group.Key}");
    foreach (var employee in group)
    {
        Console.WriteLine($" - {employee.Name}");
    }
}
```

Q)**If you have a list of customers and each customer has a list of orders, how would you use LINQ to select all orders from all customers using a single query?** <br>
Answer: You can use the SelectMany method to flatten the lists into a single collection of orders.
```
var allOrders = customers.SelectMany(c => c.Orders);
```
Q) Using LINQ, how would you convert a list of strings to uppercase? <br>

Answer: The Select method can be used to project each string to its uppercase variant.

```
var upperCaseStrings = strings.Select(s => s.ToUpper());
```

Q) You have a collection of customer records and need to find all customers who have not placed an order in the last year. Additionally, you want to sort these customers by the date of their last order, oldest first. <br>
Solution:

```
var inactiveCustomers = customers
    .Where(c => c.Orders.All(o => o.OrderDate < DateTime.Now.AddYears(-1)))
    .OrderBy(c => c.Orders.Max(o => o.OrderDate));
```

Q) You need to update the status of all pending orders to ‘Cancelled’ if they are more than 30 days old. <br>
Solution:
```
orders
    .Where(o => o.Status == "Pending" && o.OrderDate < DateTime.Now.AddDays(-30))
    .ToList()
    .ForEach(o => o.Status = "Cancelled");
```

Q) You’re tasked with identifying all customers who have placed more than five orders, each over $100, within the last year <br>
Solution:
```
var vipCustomers = customers
    .Where(c => c.Orders
        .Where(o => o.OrderDate >= DateTime.Now.AddYears(-1) && o.TotalAmount > 100)
        .Count() > 5);
```

Q) Scenario: **You are developing a logging framework for an application that needs to support multiple logging strategies, such as writing logs to a file, sending logs to a remote server, and displaying logs in the console. How would you use delegates to implement this flexible logging system?** <br>
Answer:
Delegates can be used to define logging strategies as methods with a common signature, such as **Action<string>** representing a method that accepts a log message as input. I would define a delegate type for this signature and declare a delegate variable to represent the current logging strategy. Then, I would implement different logging methods for each strategy, such as writing logs to a file, sending logs to a remote server, and displaying logs in the console. At runtime, I would assign the appropriate logging method to the delegate variable based on the selected logging strategy. This allows the logging framework to switch between different logging strategies dynamically without modifying the core logic.

Q) You are building a notification system for an application where different components need to subscribe to various events. How would you use delegates to implement this system? <br>
Answer:
Delegates can be used to define event handlers for different types of events in the notification system. First, I would define delegate types representing the signature of the event handlers, such as **Action<T>** or **EventHandler<T>**. Then, I would declare events using these delegate types in the classes where events are raised. Components interested in receiving notifications would subscribe to these events by attaching their event handler methods to the corresponding delegates using the += operator. When an event occurs, the associated delegate invokes all subscribed event handler methods, notifying all interested components.

## Async/Await:
Q) An API needs to enforce a timeout for a third-party service call that’s occasionally slow to respond. How can async/await help implement this timeout? <br>
Answer:
```
public async Task<string> CallServiceWithTimeoutAsync()
{
    var serviceCall = CallThirdPartyServiceAsync();
    var timeout = Task.Delay(TimeSpan.FromSeconds(10));

    var completedTask = await Task.WhenAny(serviceCall, timeout);
    if (completedTask == serviceCall)
    {
        return await serviceCall;
    }
    else
    {
        throw new TimeoutException("The service call timed out.");
    }
}
```
async/await combined with Task.WhenAny allows you to await multiple tasks and proceed with whichever completes first, enabling the implementation of a timeout.

Q) **An application needs to query a database and then perform some CPU-bound work on the results. How can async/await be utilized effectively in this scenario? **<br>

Answer:
```
public async Task<List<ProcessedData>> QueryAndProcessDataAsync()
{
    var queryResult = await GetDataFromDatabaseAsync();
    var processedDataTasks = queryResult.Select(data => Task.Run(() => ProcessData(data)));
    var processedData = await Task.WhenAll(processedDataTasks);
    return processedData.ToList();
}
```

Q) You need to process a large number of records in a batch job. Each record requires a time-consuming calculation. How would async/await improve this process? <br>

Answer:
```
public async Task ProcessRecordsAsync(IEnumerable<Record> records)
{
    var tasks = records.Select(record => ProcessRecordAsync(record));
    await Task.WhenAll(tasks);
}

private async Task ProcessRecordAsync(Record record)
{
    // Time-consuming calculations
    await Task.Delay(1000); // Simulating async work
    record.Processed = true;
}
```
async/await allows processing multiple records in parallel, significantly speeding up the overall batch job.

Q) You have a web application that needs to call multiple web services to gather data for a dashboard. How would you use async/await to optimize this process? <br>

```
public async Task<DashboardData> GetDashboardDataAsync()
{
    var service1Data = GetService1DataAsync();
    var service2Data = GetService2DataAsync();
    var service3Data = GetService3DataAsync();

    await Task.WhenAll(service1Data, service2Data, service3Data);

    return new DashboardData
    {
        Service1Data = await service1Data,
        Service2Data = await service2Data,
        Service3Data = await service3Data
    };
}
```
Using async/await allows each service call to run concurrently, reducing the overall time to gather all the necessary data.