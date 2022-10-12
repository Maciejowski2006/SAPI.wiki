# Welcome to the getting started tutorial. Here you will learn how to create your own API using SAPI.

## What are we building today?
You will create an API for clients to add themselves to the queue and send a custom message, and respond back with messages from previous request.

## Prerequisites
- Basic knowledge of C#
- (optionally) REST Client ([Postman](https://www.postman.com/), [Insomnia](https://insomnia.rest))

## Step 1 - Create a new console application.
I'm using JetBrains Rider, but the process is mainly the same:
I recommend using .NET 6.0 SDK, but it should work on 5.0 as well.
![rider64_044VystlSO](https://user-images.githubusercontent.com/61437501/195455283-1a77ab43-1d23-4f67-803f-b6e287c8290f.png)

## Step 2 - Install SAPI
![rider64_rqakSzUzQY](https://user-images.githubusercontent.com/61437501/195455727-82ef56d7-110c-4e9d-9e93-59a3a225f3c7.png)
Install steps for Visual Studio: Tools -> NuGet Package Manager -> Manage NuGet Packages for Solution... -> Browse -> SAPI -> Install

## Step 3 - Initialize SAPI
```cs
// Program.cs
using SAPI;
using MyAPI.Endpoints;

namespace MyAPI
{
	public class MyAPI
	{
		public static void Main(string[] args)
		{
			Server sapi = new();
			
			// Leave some space here - we will come back here later
			
			sapi.Start();
		}
	}
}

```
## Step 4 - Create your first endpoint


