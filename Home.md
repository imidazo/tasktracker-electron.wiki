Просто скопируй и вставь в нужные места следующие файлы: 
📁 README.md 
md
# TaskTracker.Electron — Локальный трекер задач

Это автономное приложение с поддержкой:
- Blazor WebAssembly UI
- ASP.NET Core API
- SQLite локальная БД
- HelpDesk интеграция (IMAP)
- Electron.NET обёртка (Windows/macOS/Linux)

## Установка

```bash
git clone https://github.com/imidazo/tasktracker-electron.git 
cd tasktracker-electron
dotnet restore
electronize start 
 
## Сборка EXE 
bash
electronize build
 
 
HelpDesk 

Настрой IMAP в appsettings.json: 
{
  "EmailSettings": {
    "ImapServer": "imap.test.ru",
    "Port": 993,
    "Username": "helpdesk@test.ru",
    "Password": "yourPassword"
  }
}
 
📁 TaskTracker.Api/Program.cs 
csharp

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddDbContext<AppDbContext>(opt =>
    opt.UseSqlite("Data Source=tracker.db"));

var app = builder.Build();

app.UseHttpsRedirection();
app.UseStaticFiles();
app.UseRouting();
app.MapControllers();

await app.RunAsync();
 
 
📁 TaskTracker.Electron/electronize.json 
json

{
  "name": "TaskTracker",
  "version": "1.0.0",
  "mainWindow": {
    "width": 1000,
    "height": 800,
    "icon": "icon.ico"
  },
  "build": {
    "appId": "com.example.tasktracker",
    "outputDirectory": "obj/Electron/Deployment"
  }
}
 
 
📁 Shared/Models/TaskItem.cs 
csharp

public class TaskItem
{
    public int Id { get; set; }
    public string Title { get; set; } = "";
    public string Description { get; set; } = "";
    public DateTime? DueDate { get; set; }
    public List<string> Flags { get; set; } = new();
    public string Project { get; set; } = "";
    public int Order { get; set; }
}
 
 
📁 Shared/Models/User.cs 
csharp

public class User
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public string Role { get; set; } = ""; // admin, it, ib, prg, helpdesk
    public string Email { get; set; } = "";
}
 
 
📁 docs/DEPLOYMENT.md 
md

# Развёртывание TaskTracker.Electron

## Требования:
- .NET 6 SDK
- ElectronNET.CLI (`dotnet tool install -g ElectronNET.CLI`)
- MailKit для IMAP

## Запуск сервера:
```bash
cd TaskTracker.Api
dotnet run
 
 
Запуск клиента: 
bash

cd ../TaskTracker.BlazorClient
dotnet run
 
 
Запуск десктоп версии: 
bash

cd ../TaskTracker.Electron
electronize start
 
 
Сборка EXE: 
bash

electronize build

📁 TaskTracker.Api/Controllers/SyncController.cs

csharp

using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using Shared.Models;
using TaskTracker.Api.Data;

namespace TaskTracker.Api.Controllers
{
    [ApiController]
    [Route("[controller]")]
    public class SyncController : ControllerBase
    {
        private readonly AppDbContext _db;

        public SyncController(AppDbContext db) => _db = db;

        [HttpGet("tasks")]
        public async Task<IActionResult> GetAllTasks() =>
            Ok(await _db.Tasks.ToListAsync());

        [HttpPost("tasks")]
        public async Task<IActionResult> SyncTasks([FromBody] List<TaskItem> tasks)
        {
            var existing = await _db.Tasks.ToListAsync();
            _db.Tasks.RemoveRange(existing);
            _db.Tasks.AddRange(tasks);
            await _db.SaveChangesAsync();
            return Ok();
        }

        [HttpDelete("tasks/{id}")]
        public async Task<IActionResult> DeleteTask(int id)
        {
            var task = await _db.Tasks.FindAsync(id);
            if (task == null) return NotFound();

            _db.Tasks.Remove(task);
            await _db.SaveChangesAsync();
            return Ok();
        }
    }
}

📁 TaskTracker.Electron/Program.cs

csharp

using System;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Hosting;
using ElectronNET.API;
using ElectronNET.API.Entities;

namespace TaskTracker.Electron
{
    public class Program
    {
        public static void Main(string[] args)
        {
            CreateHostBuilder(args).Build().Run();
        }

        public static IHostBuilder CreateHostBuilder(string[] args) =>
            Host.CreateDefaultBuilder(args)
                .ConfigureWebHostDefaults(webBuilder =>
                {
                    webBuilder.UseElectron(args);
                    webBuilder.UseStartup<Startup>();
                });
    }
}

📁 TaskTracker.Electron/Startup.cs

csharp

using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

namespace TaskTracker.Electron
{
    public class Startup
    {
        public void ConfigureServices(IServiceCollection services)
        {
            services.AddControllers();
            services.AddRazorPages();
            services.AddServerSideBlazor();
        }

        public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
        {
            if (env.IsDevelopment())
            {
                app.UseDeveloperExceptionPage();
            }

            app.UseStaticFiles();
            app.UseRouting();

            app.UseEndpoints(endpoints =>
            {
                endpoints.MapControllers();
                endpoints.MapBlazorHub();
                endpoints.MapFallbackToPage("/_Host");
            });

            // Запуск окна Electron
            Task.Run(async () =>
            {
                var windowOptions = new BrowserWindowOptions
                {
                    Show = true,
                    AutoHideMenuBar = true
                };

                var window = await Electron.WindowManager.CreateWindowAsync(windowOptions);
                window.OnClosed += () => Electron.App.Quit();
            });
        }
    }
}

📁 TaskTracker.BlazorClient/Pages/KanbanBoard.razor

razor

@page "/kanban"
@inject HttpClient Http

<h3>Kanban доска</h3>

<div style="display: flex; gap: 20px; overflow-x: auto;">
    @foreach (var column in columns)
    {
        <div style="min-width: 250px; border: 1px solid #ccc; padding: 10px; border-radius: 8px;">
            <h4>@column</h4>
            @foreach (var task in tasks.Where(t => t.Flags.Contains(column.ToLower())))
            {
                <div style="margin-bottom: 10px; background: #fff; padding: 10px; border-radius: 6px;">
                    <strong>@task.Title</strong><br/>
                    @task.Description<br/>
                    <small>Проект: @task.Project</small>
                </div>
            }
        </div>
    }
</div>

@code {
    private List<string> columns = new List<string> { "Срочные", "Важные", "Краткосрочные", "Долгосрочные" };
    private List<TaskItem> tasks = new List<TaskItem>();

    protected override async Task OnInitializedAsync()
    {
        tasks = await Http.GetFromJsonAsync<List<TaskItem>>("api/sync/tasks");
    }
}

📁 TaskTracker.BlazorClient/Pages/HelpDesk.razor

razor

@page "/helpdesk"
@inject HttpClient Http

<h3>HelpDesk задачи</h3>

<ul>
    @foreach (var task in helpdeskTasks)
    {
        <li>
            <strong>@task.Title</strong><br/>
            @task.Description
        </li>
    }
</ul>

@code {
    private List<TaskItem> helpdeskTasks = new();

    protected override async Task OnInitializedAsync()
    {
        helpdeskTasks = await Http.GetFromJsonAsync<List<TaskItem>>("api/helpdesk/tasks");
    }
}

📁 TaskTracker.Data/AppDbContext.cs

csharp

using Microsoft.EntityFrameworkCore;
using Shared.Models;

namespace TaskTracker.Data
{
    public class AppDbContext : DbContext
    {
        public DbSet<TaskItem> Tasks { get; set; }
        public DbSet<User> Users { get; set; }

        protected override void OnConfiguring(DbContextOptionsBuilder options)
            => options.UseSqlite("Data Source=tracker.db");
    }
}

📁 Shared/Models/AssignmentRule.cs

csharp

public class AssignmentRule
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public string TagFilter { get; set; } = "";
    public List<int> TeamIds { get; set; } = new();
    public int Priority { get; set; } = 0;
}

📁 Shared/Models/KanbanBoard.cs

csharp

public class KanbanBoard
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public string OwnerRole { get; set; } = ""; // admin, it, ib, prg, helpdesk
    public List<string> Columns { get; set; } = new();
}

📁 TaskTracker.Api/Controllers/HelpDeskController.cs

csharp

using Microsoft.AspNetCore.Mvc;
using Shared.Models;
using MailKit.Net.Imap;
using MailKit;
using MimeKit;

[ApiController]
[Route("[controller]")]
public class HelpDeskController : ControllerBase
{
    private readonly AppDbContext _db;

    public HelpDeskController(AppDbContext db) => _db = db;

    [HttpGet("tasks")]
    public IActionResult GetHelpDeskTasks() =>
        Ok(_db.Tasks.Where(t => t.Flags.Contains("helpdesk")));

    [HttpPost("import")]
    public async Task<IActionResult> ImportEmailTasks()
    {
        using var client = new ImapClient();
        await client.ConnectAsync("imap.test.ru", 993, true);
        await client.AuthenticateAsync("helpdesk@test.ru", "yourPassword");

        var inbox = client.Inbox;
        await inbox.OpenAsync(FolderAccess.ReadWrite);

        for (int i = 0; i < inbox.Count; i++)
        {
            var message = await inbox.GetMessageAsync(i);
            if (!message.Headers.ContainsKey("X-Processed"))
            {
                var task = new TaskItem
                {
                    Title = message.Subject,
                    Description = message.TextBody,
                    Flags = new List<string> { "helpdesk" },
                    Project = "HelpDesk",
                    CreatedAt = message.Date.DateTime
                };

                if (!_db.Tasks.Any(t => t.Title == task.Title && t.Description == task.Description))
                {
                    await _db.Tasks.AddAsync(task);
                }

                await inbox.AddFlagsAsync(i, MessageFlags.Seen | MessageFlags.Deleted, true);
            }
        }

        await _db.SaveChangesAsync();
        return Ok("Задачи импортированы");
    }
}

📁 docs/BUILD.md

md

# Build инструкция

## Требования:
- .NET SDK 6 или 7
- GitHub CLI / Git
- ElectronNET.CLI (`dotnet tool install -g ElectronNET.CLI`)

## Установка:

```bash
git clone https://github.com/imidazo/tasktracker-electron.git 
cd tasktracker-electron
dotnet restore
electronize init
electronize start

Сборка EXE: 
bash

electronize build
 
 
Настройка IMAP: 

В appsettings.json укажи: 

{
  "EmailSettings": {
    "ImapServer": "imap.test.ru",
    "Port": 993,
    "Username": "helpdesk@test.ru",
    "Password": "yourPassword"
  }
}

📁 TaskTracker.BlazorClient/Shared/TaskCard.razor

razor

<div style="border: 1px solid #ddd; padding: 10px; border-radius: 8px; margin-bottom: 10px;">
    <strong>@Task.Title</strong>
    <p>@Task.Description</p>

    @if (Task.Flags.Contains("срочная"))
    {
        <span style="background: red; color: white; padding: 2px 6px; font-size: 12px;">Срочно</span>
    }
    else if (Task.Flags.Contains("важная"))
    {
        <span style="background: orange; color: white; padding: 2px 6px; font-size: 12px;">Важно</span>
    }

    <div style="margin-top: 5px; font-size: 12px; color: gray;">
        Проект: @Task.Project
    </div>
</div>

@code {
    [Parameter] public TaskItem Task { get; set; }
}

📁 TaskTracker.Electron/wwwroot/index.html

html

<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <title>Task Tracker</title>
    <base href="~/" />
    <link href="css/bootstrap/bootstrap.min.css" rel="stylesheet" />
    <link href="css/app.css" rel="stylesheet" />
</head>
<body>
    <app>Loading...</app>
    <script src="_framework/blazor.webassembly.js"></script>
</body>
</html>

📁 TaskTracker.Api/Data/AppDbContext.cs

csharp

using Microsoft.EntityFrameworkCore;
using Shared.Models;

namespace TaskTracker.Api.Data
{
    public class AppDbContext : DbContext
    {
        public DbSet<TaskItem> Tasks { get; set; }
        public DbSet<User> Users { get; set; }

        protected override void OnConfiguring(DbContextOptionsBuilder options)
            => options.UseSqlite("Data Source=tracker.db");
    }
}

📁 TaskTracker.Api/appsettings.json

json

{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "EmailSettings": {
    "ImapServer": "imap.test.ru",
    "Port": 993,
    "Username": "helpdesk@test.ru",
    "Password": "yourPassword"
  }
}

📁 TaskTracker.Electron/TaskTracker.Electron.csproj

xml

<Project Sdk="Microsoft.NET.Sdk.Web">

  <PropertyGroup>
    <TargetFramework>net6.0</TargetFramework>
    <OutputType>Exe</OutputType>
    <RazorLangVersion>3.0</RazorLangVersion>
    <UseElectron>true</UseElectron>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="ElectronNET.API" Version="16.1.0" />
    <PackageReference Include="Microsoft.AspNetCore.Components.WebAssembly.Server" Version="6.0.0" />
  </ItemGroup>

  <ItemGroup>
    <ProjectReference Include="..\TaskTracker.Api\TaskTracker.Api.csproj" />
  </ItemGroup>

</Project>

📁 TaskTracker.BlazorClient/TaskTracker.BlazorClient.csproj

xml

<Project Sdk="Microsoft.NET.Sdk.Razor">

  <PropertyGroup>
    <TargetFramework>net6.0</TargetFramework>
    <RazorLangVersion>6.0</RazorLangVersion>
    <UseBlazorWebAssembly>true</UseBlazorWebAssembly>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.AspNetCore.Components.WebAssembly" Version="6.0.0" />
    <PackageReference Include="Microsoft.AspNetCore.Components.WebAssembly.DevServer" Version="6.0.0" PrivateAssets="all" />
  </ItemGroup>

  <ItemGroup>
    <ProjectReference Include="..\Shared\Shared.csproj" />
  </ItemGroup>

</Project>

📁 Shared/Shared.csproj

xml

<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net6.0</TargetFramework>
  </PropertyGroup>

</Project>

📁 TaskTracker.Api/TaskTracker.Api.csproj

xml

<Project Sdk="Microsoft.NET.Sdk.Web">

  <PropertyGroup>
    <TargetFramework>net6.0</TargetFramework>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.EntityFrameworkCore.Sqlite" Version="6.0.0" />
    <PackageReference Include="MailKit" Version="3.4.0" />
  </ItemGroup>

  <ItemGroup>
    <ProjectReference Include="..\Shared\Shared.csproj" />
  </ItemGroup>

</Project>

📁 TaskTracker.Api/Services/EmailTaskService.cs

csharp

using System.Net.Mail;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;
using Shared.Models;
using TaskTracker.Api.Data;
using MailKit.Net.Imap;
using MimeKit;

namespace TaskTracker.Api.Services
{
    public class EmailTaskService : IHostedService
    {
        private readonly ILogger<EmailTaskService> _logger;

        public EmailTaskService(ILogger<EmailTaskService> logger)
        {
            _logger = logger;
        }

        public Task StartAsync(CancellationToken cancellationToken)
        {
            _logger.LogInformation("Служба импорта задач из почты запущена");
            Task.Run(() => ImportTasksFromEmail(cancellationToken));
            return Task.CompletedTask;
        }

        private async Task ImportTasksFromEmail(CancellationToken ct)
        {
            while (!ct.IsCancellationRequested)
            {
                try
                {
                    using var client = new ImapClient();
                    await client.ConnectAsync("imap.test.ru", 993, true);
                    await client.AuthenticateAsync("helpdesk@test.ru", "yourPassword");

                    var inbox = client.Inbox;
                    await inbox.OpenAsync(FolderAccess.ReadWrite);

                    for (int i = 0; i < inbox.Count; i++)
                    {
                        var message = await inbox.GetMessageAsync(i);
                        if (!message.Headers.ContainsKey("X-Processed"))
                        {
                            var task = new TaskItem
                            {
                                Title = message.Subject,
                                Description = message.TextBody,
                                Flags = new List<string> { "helpdesk" },
                                Project = "HelpDesk",
                                CreatedAt = message.Date.DateTime
                            };

                            // Сохранение через API или БД
                            // Можно добавить логику сохранения в SQLite

                            await inbox.AddFlagsAsync(i, MessageFlags.Seen | MessageFlags.Deleted, true);
                        }
                    }

                    await client.DisconnectAsync(true);
                }
                catch (Exception ex)
                {
                    _logger.LogError(ex, "Ошибка при импорте писем");
                }

                await Task.Delay(TimeSpan.FromMinutes(5), ct); // Каждые 5 минут
            }
        }

        public Task StopAsync(CancellationToken cancellationToken)
        {
            _logger.LogInformation("Служба импорта завершена");
            return Task.CompletedTask;
        }
    }
}

📁 TaskTracker.Api/StartupExtensions.cs 

(Регистрация сервисов и миграций)  

csharp

using Microsoft.EntityFrameworkCore;
using TaskTracker.Api.Data;
using Microsoft.Extensions.DependencyInjection;

public static class StartupExtensions
{
    public static void AddAppDbContext(this IServiceCollection services)
    {
        services.AddDbContext<AppDbContext>(options =>
            options.UseSqlite("Data Source=tracker.db"));
    }

    public static void ApplyMigrations(this IApplicationBuilder app)
    {
        using var scope = app.ApplicationServices.CreateScope();
        var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
        db.Database.Migrate();
    }
}

📁 TaskTracker.Electron/Controllers/BoardController.cs

csharp

using Microsoft.AspNetCore.Mvc;
using Shared.Models;

[ApiController]
[Route("[controller]")]
public class BoardController : ControllerBase
{
    private static List<KanbanBoard> boards = new()
    {
        new KanbanBoard
        {
            Id = 1,
            Name = "IT Задачи",
            OwnerRole = "it",
            Columns = new List<string> { "Срочные", "Важные", "Краткосрочные", "Долгосрочные" }
        },
        new KanbanBoard
        {
            Id = 2,
            Name = "HelpDesk",
            OwnerRole = "helpdesk",
            Columns = new List<string> { "Почта", "Обращения" }
        }
    };

    [HttpGet("{id}")]
    public IActionResult Get(int id) =>
        Ok(boards.FirstOrDefault(b => b.Id == id));

    [HttpGet]
    public IActionResult GetAll() => Ok(boards);

    [HttpPost]
    public IActionResult Create([FromBody] KanbanBoard board)
    {
        board.Id = boards.Count > 0 ? boards.Max(b => b.Id) + 1 : 1;
        boards.Add(board);
        return Ok(board);
    }
}

📁 TaskTracker.BlazorClient/Shared/Components/TeamSelector.razor

razor

@typeparam TItem

<label>@Label</label>
<select @bind="selectedId">
    @foreach (var team in Teams)
    {
        <option value="@team.Id">@team.Name</option>
    }
</select>

@code {
    [Parameter] public string Label { get; set; } = "";
    [Parameter] public List<Team> Teams { get; set; } = new();
    [Parameter] public int selectedId { get; set; }
    [Parameter] public EventCallback<int> selectedIdChanged { get; set; }
}

📁 TaskTracker.Api/Models/Team.cs

csharp

namespace Shared.Models
{
    public class Team
    {
        public int Id { get; set; }
        public string Name { get; set; } = "";
        public List<int> MemberIds { get; set; } = new();
    }
}

📁 TaskTracker.Api/Program.cs — регистрация сервиса 

Добавь в Program.cs: 

csharp

// Регистрация DbContext
builder.Services.AddDbContext<AppDbContext>(opt =>
    opt.UseSqlite("Data Source=tracker.db"));

// Добавление фоновой службы импорта писем
builder.Services.AddHostedService<EmailTaskService>();

// Включение контроллеров
builder.Services.AddControllers();

var app = builder.Build();

app.UseHttpsRedirection();
app.UseRouting();
app.UseEndpoints(endpoints =>
{
    endpoints.MapControllers();
});

📁 TaskTracker.BlazorClient/Pages/Boards.razor

razor

@page "/boards"
@inject HttpClient Http

<h3>Доски</h3>

<ul>
    @foreach (var board in boards)
    {
        <li>
            <a href="/kanban/@board.Id">@board.Name</a> — @board.OwnerRole
        </li>
    }
</ul>

@code {
    private List<KanbanBoard> boards = new();

    protected override async Task OnInitializedAsync()
    {
        boards = await Http.GetFromJsonAsync<List<KanbanBoard>>("api/board");
    }
}

📁 TaskTracker.Electron/wwwroot/css/app.css — базовые стили для досок

css

.kanban-board {
    display: flex;
    gap: 20px;
    overflow-x: auto;
    padding: 10px;
}

.kanban-column {
    min-width: 250px;
    flex: 1;
    background-color: #f9f9f9;
    border-radius: 8px;
    padding: 10px;
    box-shadow: 0 2px 5px rgba(0,0,0,0.1);
}

.task-card {
    background: white;
    border: 1px solid #ddd;
    border-radius: 6px;
    padding: 10px;
    margin-bottom: 10px;
    cursor: grab;
}

.task-card:hover {
    transform: scale(1.02);
    box-shadow: 0 4px 8px rgba(0,0,0,0.15);
}

.flag-urgent {
    background-color: red;
    color: white;
    padding: 2px 6px;
    font-size: 12px;
    border-radius: 4px;
}

.flag-important {
    background-color: orange;
    color: white;
    padding: 2px 6px;
    font-size: 12px;
    border-radius: 4px;
}

📁 TaskTracker.Api/Controllers/AuditController.cs — логирование действий

csharp

using Microsoft.AspNetCore.Mvc;
using Shared.Models;

[ApiController]
[Route("[controller]")]
public class AuditController : ControllerBase
{
    private static List<AuditLog> logs = new();

    [HttpGet]
    public IActionResult GetAll() => Ok(logs);

    [HttpPost]
    public IActionResult Log([FromBody] AuditLog log)
    {
        log.Timestamp = DateTime.Now;
        logs.Add(log);
        return Ok();
    }
}

public class AuditLog
{
    public int Id { get; set; }
    public string Action { get; set; } = "";
    public string Details { get; set; } = "";
    public string UserId { get; set; } = "";
    public string UserName { get; set; } = "";
    public DateTime Timestamp { get; } = DateTime.Now;
}

📁 TaskTracker.Electron/wwwroot/index.html — обновленный стиль

html

<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <title>Task Tracker</title>
    <base href="~/" />
    <link href="css/bootstrap/bootstrap.min.css" rel="stylesheet" />
    <link href="css/app.css" rel="stylesheet" />
</head>
<body>
    <app>Loading...</app>
    <div id="blazor-error-ui">
        An unhandled error has occurred.
        <a href="">Reload</a>
    </div>
    <script src="_framework/blazor.webassembly.js"></script>
</body>
</html>

