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

📁 TaskTracker.BlazorClient/Pages/Index.razor — главная страница клиента

razor

@page "/"
@inject HttpClient Http

<h3>Главная</h3>

<p>Выберите доску:</p>

<ul>
    <li><a href="/kanban">Kanban Доска</a></li>
    <li><a href="/helpdesk">HelpDesk Задачи</a></li>
    <li><a href="/boards">Управление досками</a></li>
</ul>

<div>
    <h4>Создать новую задачу</h4>
    <input placeholder="Заголовок" @bind="newTask.Title" />
    <br/>
    <textarea placeholder="Описание" @bind="newTask.Description"></textarea>
    <br/>
    <button @onclick="CreateTask">Сохранить</button>
</div>

@code {
    private TaskItem newTask = new();

    private async Task CreateTask()
    {
        await Http.PostAsJsonAsync("api/sync/tasks", newTask);
        newTask = new();
    }
}

📁 Shared/Models/AssignmentRule.cs — правила назначения задач

csharp

public class AssignmentRule
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public string TagFilter { get; set; } = "";
    public List<int> TeamIds { get; set; } = new();
    public int Priority { get; set; } = 0;
}

📁 TaskTracker.Api/Controllers/RuleController.cs — управление правилами

csharp

[ApiController]
[Route("[controller]")]
public class RuleController : ControllerBase
{
    private static List<AssignmentRule> rules = new()
    {
        new AssignmentRule
        {
            Id = 1,
            Name = "IT Правило",
            TagFilter = "it",
            TeamIds = new List<int> { 1 },
            Priority = 2
        },
        new AssignmentRule
        {
            Id = 2,
            Name = "ИБ Правило",
            TagFilter = "ib",
            TeamIds = new List<int> { 2 },
            Priority = 1
        }
    };

    [HttpGet]
    public IActionResult GetAll() => Ok(rules);

    [HttpPost]
    public IActionResult Add([FromBody] AssignmentRule rule)
    {
        rule.Id = rules.Count > 0 ? rules.Max(r => r.Id) + 1 : 1;
        rules.Add(rule);
        return Ok(rule);
    }

    [HttpDelete("{id}")]
    public IActionResult Delete(int id)
    {
        var rule = rules.FirstOrDefault(r => r.Id == id);
        if (rule != null)
        {
            rules.Remove(rule);
            return Ok();
        }
        return NotFound();
    }
}

📁 TaskTracker.Electron/wwwroot/css/app.css — дополнительные стили для интерфейса

css

body {
    font-family: 'Segoe UI', sans-serif;
    background-color: #f9f9f9;
    color: #333;
}

a {
    color: #0366d6;
    text-decoration: none;
}

a:hover {
    text-decoration: underline;
}

button {
    background-color: #0366d6;
    color: white;
    border: none;
    padding: 6px 12px;
    border-radius: 4px;
    cursor: pointer;
}

button:hover {
    background-color: #0255b8;
}

📁 TaskTracker.BlazorClient/Pages/Rules.razor — редактирование правил

razor

@page "/rules"
@inject HttpClient Http

<h3>Правила назначения задач</h3>

@foreach (var rule in rules)
{
    <div style="border: 1px solid #ccc; margin-bottom: 10px; padding: 10px;">
        <strong>@rule.Name</strong><br/>
        Тег: @rule.TagFilter<br/>
        Команды: @string.Join(", ", rule.TeamIds)<br/>
        Приоритет: @rule.Priority
    </div>
}

<button @onclick="AddRule">Добавить правило</button>

@code {
    private List<AssignmentRule> rules = new();

    protected override async Task OnInitializedAsync()
    {
        rules = await Http.GetFromJsonAsync<List<AssignmentRule>>("api/rule");
    }

    private void AddRule()
    {
        // Логика добавления нового правила
    }
}

📁 TaskTracker.BlazorClient/Pages/Users.razor — управление пользователями

razor

@page "/users"
@inject HttpClient Http

<h3>Пользователи</h3>

<table class="table">
    <thead>
        <tr>
            <th>ID</th>
            <th>Имя</th>
            <th>Роль</th>
            <th>Email</th>
        </tr>
    </thead>
    <tbody>
        @foreach (var user in users)
        {
            <tr>
                <td>@user.Id</td>
                <td>@user.Name</td>
                <td>@user.Role.ToUpper()</td>
                <td>@user.Email</td>
            </tr>
        }
    </tbody>
</table>

@code {
    private List<User> users = new();

    protected override async Task OnInitializedAsync()
    {
        users = await Http.GetFromJsonAsync<List<User>>("api/users");
    }
}

📁 TaskTracker.Api/Controllers/UserController.cs — API пользователей

csharp

[ApiController]
[Route("[controller]")]
public class UserController : ControllerBase
{
    private static List<User> users = new()
    {
        new User { Id = 1, Name = "Админ", Role = "admin", Email = "admin@test.ru" },
        new User { Id = 2, Name = "Иван IT", Role = "it", Email = "ivan.it@test.ru" },
        new User { Id = 3, Name = "Петр ИБ", Role = "ib", Email = "petr.ib@test.ru" }
    };

    [HttpGet]
    public IActionResult GetAll() => Ok(users);

    [HttpPost]
    public IActionResult Create([FromBody] User user)
    {
        user.Id = users.Count > 0 ? users.Max(u => u.Id) + 1 : 1;
        users.Add(user);
        return Ok(user);
    }
}

📁 TaskTracker.Electron/Controllers/UserController.cs — если используется отдельно

csharp

[ApiController]
[Route("api/user")]
public class UserController : ControllerBase
{
    private readonly AppDbContext _db;

    public UserController(AppDbContext db) => _db = db;

    [HttpGet]
    public async Task<IActionResult> GetAll() =>
        Ok(await _db.Users.ToListAsync());

    [HttpPost]
    public async Task<IActionResult> Add([FromBody] User user)
    {
        await _db.Users.AddAsync(user);
        await _db.SaveChangesAsync();
        return Ok(user);
    }
}

📁 TaskTracker.Electron/wwwroot/icon.ico 

(иконка приложения) 

📌 Эту можно взять любую иконку .ico или сгенерировать через:
🔗 https://convertico.org/   

📁 TaskTracker.Electron/Views/Home/Index.cshtml — если используешь Razor Pages

html

@page
@model IndexModel
@{
    ViewData["Title"] = "Task Tracker";
}

<div class="text-center">
    <h1 class="display-4">Добро пожаловать в Task Tracker</h1>
    <p>Выберите доску слева.</p>
</div>

📁 TaskTracker.Electron/Views/Shared/_Layout.cshtml

html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8" />
    <title>@ViewData["Title"]</title>
    <link rel="stylesheet" href="~/css/site.css" />
</head>
<body>
    <header>
        <nav class="navbar navbar-expand-sm navbar-toggleable-sm navbar-light bg-white border-bottom box-shadow mb-3">
            <div class="container">
                <a class="navbar-brand" asp-page="/Index">Task Tracker</a>
                <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target=".navbar-collapse" aria-controls="navbarSupportedContent"
                        aria-expanded="false" aria-label="Toggle navigation">
                    <span class="navbar-toggler-icon"></span>
                </button>
                <div class="navbar-collapse collapse d-sm-inline-flex justify-content-between">
                    <ul class="navbar-nav flex-grow-1">
                        <li class="nav-item">
                            <a class="nav-link text-dark" asp-page="/Boards">Доски</a>
                        </li>
                        <li class="nav-item">
                            <a class="nav-link text-dark" asp-page="/Rules">Правила</a>
                        </li>
                    </ul>
                </div>
            </div>
        </nav>
    </header>

    <div class="container">
        <main role="main" class="pb-3">
            @RenderBody()
        </main>
    </div>

    <footer class="border-top footer text-muted">
        <div class="container">
            &copy; 2025 - Task Tracker
        </div>
    </footer>

    <script src="~/lib/jquery/dist/jquery.min.js"></script>
    <script src="~/js/bootstrap.bundle.min.js"></script>
    <script src="~/js/site.js" asp-append-version="true"></script>

    @await RenderSectionAsync("Scripts", required: false)
</body>
</html>

📁 TaskTracker.Electron/wwwroot/js/site.js

javascript

document.addEventListener('DOMContentLoaded', function () {
    console.log('Task Tracker загружен');
});

📁 TaskTracker.Electron/wwwroot/css/site.css

css

body {
    padding-top: 60px;
    padding-bottom: 20px;
}

📁 TaskTracker.Api/Controllers/TeamController.cs

csharp

using Microsoft.AspNetCore.Mvc;
using Shared.Models;

[ApiController]
[Route("[controller]")]
public class TeamController : ControllerBase
{
    private static List<Team> teams = new()
    {
        new Team { Id = 1, Name = "Команда IT", MemberIds = new List<int>{ 2 } },
        new Team { Id = 2, Name = "Команда ИБ", MemberIds = new List<int>{ 3 } },
        new Team { Id = 3, Name = "Команда PRG", MemberIds = new List<int>{ 4 } }
    };

    [HttpGet]
    public IActionResult GetAll() => Ok(teams);

    [HttpPost]
    public IActionResult Create([FromBody] Team team)
    {
        team.Id = teams.Count > 0 ? teams.Max(t => t.Id) + 1 : 1;
        teams.Add(team);
        return Ok(team);
    }

    [HttpDelete("{id}")]
    public IActionResult Delete(int id)
    {
        var team = teams.FirstOrDefault(t => t.Id == id);
        if (team != null)
        {
            teams.Remove(team);
            return Ok();
        }
        return NotFound();
    }
}

📁 Shared/Models/Team.cs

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

📁 TaskTracker.BlazorClient/Pages/Teams.razor

razor

@page "/teams"
@inject HttpClient Http

<h3>Команды</h3>

<table class="table">
    <thead>
        <tr>
            <th>ID</th>
            <th>Название</th>
            <th>Участники</th>
        </tr>
    </thead>
    <tbody>
        @foreach (var team in teams)
        {
            <tr>
                <td>@team.Id</td>
                <td>@team.Name</td>
                <td>@string.Join(", ", team.MemberIds)</td>
            </tr>
        }
    </tbody>
</table>

<button @onclick="AddTeam">Добавить команду</button>

@code {
    private List<Team> teams = new();

    protected override async Task OnInitializedAsync()
    {
        teams = await Http.GetFromJsonAsync<List<Team>>("api/team");
    }

    private void AddTeam()
    {
        // Логика добавления новой команды
    }
}

📁 TaskTracker.Electron/wwwroot/index.html — обновлённый стиль и структура

html

<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <title>Task Tracker</title>
    <base href="~/" />
    <link href="css/bootstrap/bootstrap.min.css" rel="stylesheet" />
    <link href="css/app.css" rel="stylesheet" />
    <link rel="icon" type="image/x-icon" href="favicon.ico">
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

📁 TaskTracker.Electron/wwwroot/css/bootstrap/bootstrap.min.css 

(пример содержимого — полная версия доступна через CDN или NuGet)  

css

/* Это сокращённая версия для примера */
body {
    font-family: -apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,"Helvetica Neue",Arial,"Noto Sans",sans-serif,"Apple Color Emoji","Segoe UI Emoji","Segoe UI Symbol","Noto Color Emoji";
}

.table {
    width: 100%;
    margin-bottom: 1rem;
    background-color: transparent;
    border-collapse: collapse;
}

.table th,
.table td {
    padding: 0.75rem;
    vertical-align: top;
    border-top: 1px solid #dee2e6;
}

📁 TaskTracker.Electron/wwwroot/css/app.css — дополнительные стили

css

.task-card {
    background-color: white;
    border-radius: 8px;
    padding: 10px;
    margin-bottom: 10px;
    box-shadow: 0 2px 4px rgba(0,0,0,0.1);
    cursor: grab;
}

.task-card:hover {
    transform: scale(1.01);
}

.task-title {
    font-weight: bold;
    font-size: 16px;
}

.task-description {
    font-size: 14px;
    color: #333;
}

.flag {
    display: inline-block;
    padding: 2px 6px;
    font-size: 10px;
    border-radius: 4px;
    color: white;
    margin-right: 5px;
}

.flag-urgent {
    background-color: red;
}

.flag-important {
    background-color: orange;
}

.flag-short-term {
    background-color: blue;
}

.flag-long-term {
    background-color: green;
}

📁 TaskTracker.Api/Program.cs — точка входа API

csharp

var builder = WebApplication.CreateBuilder(args);

// Добавление сервисов
builder.Services.AddDbContext<AppDbContext>(opt =>
    opt.UseSqlite("Data Source=tracker.db"));

builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseHttpsRedirection();
app.UseStaticFiles();
app.UseRouting();
app.MapControllers();

await app.RunAsync();

📁 TaskTracker.Api/appsettings.Development.json

json

{
  "Logging": {
    "LogLevel": {
      "Default": "Debug",
      "Microsoft.AspNetCore": "Debug"
    }
  }
}

📁 TaskTracker.Electron/Properties/launchSettings.json

json

{
  "profiles": {
    "IIS Express": {
      "commandName": "IISExpress",
      "launchBrowser": true,
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    },
    "TaskTracker.Electron": {
      "commandName": "Project",
      "dotnetRunMessages": "true",
      "launchBrowser": "true",
      "applicationUrl": "https://localhost:5001;http://localhost:5000",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}

📁 TaskTracker.Electron/Startup.cs — полная версия

csharp

using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        services.AddRazorPages();
        services.AddServerSideBlazor();
        services.AddControllers();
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
            endpoints.MapBlazorHub();
            endpoints.MapFallbackToPage("/_Host");
            endpoints.MapControllers();
        });
    }
}

📁 TaskTracker.Electron/Program.cs — полная версия

csharp

using Microsoft.AspNetCore.Hosting;
using ElectronNET.API;
using ElectronNET.API.Entities;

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
                webBuilder.UseUrls("https://localhost:5001");
            });
}

📁 TaskTracker.BlazorClient/Pages/BoardDetails.razor

razor

@page "/kanban/{boardId:int}"
@inject HttpClient Http

<h3>Доска: @board?.Name</h3>

@if (board == null)
{
    <p>Загрузка доски...</p>
}
else
{
    <div style="display: flex; gap: 20px; overflow-x: auto;">
        @foreach (var column in board.Columns)
        {
            <div style="min-width: 250px; border: 1px solid #ccc; padding: 10px; border-radius: 8px;">
                <h4>@column</h4>
                @foreach (var task in tasks.Where(t => t.Flags.Contains(column.ToLower())))
                {
                    <div class="task-card">
                        <strong>@task.Title</strong><br/>
                        @task.Description<br/>
                        <small>Проект: @task.Project</small>
                    </div>
                }
            </div>
        }
    </div>
}

@code {
    [Parameter] public int BoardId { get; set; }
    private KanbanBoard? board;
    private List<TaskItem> tasks = new();

    protected override async Task OnInitializedAsync()
    {
        board = await Http.GetFromJsonAsync<KanbanBoard>($"api/board/{BoardId}");
        tasks = await Http.GetFromJsonAsync<List<TaskItem>>("api/sync/tasks");
    }
}

📁 TaskTracker.Electron/wwwroot/favicon.ico 

(можно использовать любую иконку .ico, например, из:
🔗 [https://favicon.io/favicon-creator/ ](https://favicon.io/favicon-creator/) )

📁 TaskTracker.Api/Controllers/AssignmentRuleController.cs

csharp

using Microsoft.AspNetCore.Mvc;
using Shared.Models;

[ApiController]
[Route("[controller]")]
public class AssignmentRuleController : ControllerBase
{
    private static List<AssignmentRule> rules = new()
    {
        new AssignmentRule
        {
            Id = 1,
            Name = "IT Правило",
            TagFilter = "it",
            TeamIds = new List<int> { 1 },
            Priority = 2
        },
        new AssignmentRule
        {
            Id = 2,
            Name = "ИБ Правило",
            TagFilter = "ib",
            TeamIds = new List<int> { 2 },
            Priority = 1
        }
    };

    [HttpGet]
    public IActionResult GetAll() => Ok(rules);

    [HttpPost]
    public IActionResult Add([FromBody] AssignmentRule rule)
    {
        rule.Id = rules.Count > 0 ? rules.Max(r => r.Id) + 1 : 1;
        rules.Add(rule);
        return Ok(rule);
    }

    [HttpDelete("{id}")]
    public IActionResult Delete(int id)
    {
        var rule = rules.FirstOrDefault(r => r.Id == id);
        if (rule != null)
        {
            rules.Remove(rule);
            return Ok();
        }
        return NotFound();
    }
}

📁 TaskTracker.BlazorClient/Pages/Rules.razor

razor

@page "/rules"
@inject HttpClient Http

<h3>Правила назначения задач</h3>

<table class="table">
    <thead>
        <tr>
            <th>ID</th>
            <th>Название</th>
            <th>Тег</th>
            <th>Команды</th>
            <th>Приоритет</th>
        </tr>
    </thead>
    <tbody>
        @foreach (var rule in rules)
        {
            <tr>
                <td>@rule.Id</td>
                <td>@rule.Name</td>
                <td>@rule.TagFilter</td>
                <td>@string.Join(", ", rule.TeamIds)</td>
                <td>@rule.Priority</td>
            </tr>
        }
    </tbody>
</table>

<button @onclick="AddRule">Добавить правило</button>

@code {
    private List<AssignmentRule> rules = new();

    protected override async Task OnInitializedAsync()
    {
        rules = await Http.GetFromJsonAsync<List<AssignmentRule>>("api/rule");
    }

    private void AddRule()
    {
        // Логика добавления нового правила
    }
}

📁 TaskTracker.BlazorClient/Pages/EditTaskModal.razor

razor

<div class="modal" tabindex="-1" role="dialog" style="@(Visible ? "" : "display:none")">
    <div class="modal-dialog" role="document">
        <div class="modal-content">
            <div class="modal-header">
                <h5 class="modal-title">Редактировать задачу</h5>
                <button type="button" class="btn-close" @onclick="Close"></button>
            </div>
            <div class="modal-body">
                <input placeholder="Заголовок" @bind="Task.Title" />
                <textarea placeholder="Описание" @bind="Task.Description"></textarea>
                <select @bind="SelectedFlag">
                    <option value="срочная">Срочная</option>
                    <option value="важная">Важная</option>
                    <option value="краткосрочная">Краткосрочная</option>
                    <option value="долгосрочная">Долгосрочная</option>
                </select>
            </div>
            <div class="modal-footer">
                <button type="button" class="btn btn-primary" @onclick="Save">Сохранить</button>
                <button type="button" class="btn btn-secondary" @onclick="Close">Отмена</button>
            </div>
        </div>
    </div>
</div>

@code {
    [Parameter] public TaskItem Task { get; set; } = new();
    [Parameter] public string SelectedFlag { get; set; } = "";

    [Parameter] public bool Visible { get; set; } = false;
    [Parameter] public EventCallback<bool> VisibleChanged { get; set; }

    private async Task Save()
    {
        await Http.PostAsJsonAsync("api/sync/tasks", Task);
        await Close();
    }

    private async Task Close()
    {
        await VisibleChanged.InvokeAsync(false);
    }
}

📁 TaskTracker.Electron/wwwroot/css/modal.css

css

.modal {
    position: fixed;
    top: 0;
    left: 0;
    z-index: 1050;
    display: block;
    width: 100%;
    height: 100%;
    overflow: hidden;
    outline: 0;
    background-color: rgba(0,0,0,0.5);
}

.modal-dialog {
    position: relative;
    width: auto;
    margin: 10% auto;
    pointer-events: none;
}

.modal-content {
    position: relative;
    display: flex;
    flex-direction: column;
    width: 100%;
    pointer-events: auto;
    background-color: #fff;
    background-clip: padding-box;
    border: 1px solid rgba(0,0,0,0.2);
    border-radius: 0.3rem;
}

📁 TaskTracker.Api/Controllers/HistoryController.cs

csharp

using Microsoft.AspNetCore.Mvc;
using Shared.Models;

[ApiController]
[Route("[controller]")]
public class HistoryController : ControllerBase
{
    private static List<TaskHistory> history = new();

    [HttpGet]
    public IActionResult GetHistory() => Ok(history);

    [HttpPost]
    public async Task<IActionResult> LogChange([FromBody] TaskHistory log)
    {
        log.Timestamp = DateTime.Now;
        history.Add(log);
        return Ok();
    }
}

📁 Shared/Models/TaskHistory.cs

csharp

public class TaskHistory
{
    public int Id { get; set; }
    public int TaskId { get; set; }
    public string OldDescription { get; set; } = "";
    public string NewDescription { get; set; } = "";
    public bool? OldCompleted { get; set; }
    public bool? NewCompleted { get; set; }
    public string ChangedBy { get; set; } = "";
    public DateTime Timestamp { get; } = DateTime.Now;
}

📁 TaskTracker.BlazorClient/Pages/TaskHistoryPage.razor

razor

@page "/history"
@inject HttpClient Http

<h3>История изменений</h3>

<table class="table">
    <thead>
        <tr>
            <th>Дата</th>
            <th>Пользователь</th>
            <th>Изменение</th>
        </tr>
    </thead>
    <tbody>
        @foreach (var entry in history)
        {
            <tr>
                <td>@entry.Timestamp.ToString("yyyy-MM-dd HH:mm:ss")</td>
                <td>@entry.ChangedBy</td>
                <td>Задача @entry.TaskId: "@entry.OldDescription" → "@entry.NewDescription"</td>
            </tr>
        }
    </tbody>
</table>

@code {
    private List<TaskHistory> history = new();

    protected override async Task OnInitializedAsync()
    {
        history = await Http.GetFromJsonAsync<List<TaskHistory>>("api/history");
    }
}

📁 TaskTracker.Electron/wwwroot/index.html — полный пример

html

<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <title>Task Tracker</title>
    <base href="~/" />
    <link href="css/bootstrap/bootstrap.min.css" rel="stylesheet" />
    <link href="css/app.css" rel="stylesheet" />
    <link rel="icon" type="image/x-icon" href="favicon.ico">
</head>
<body>
    <app>Loading...</app>
    <script src="_framework/blazor.webassembly.js"></script>
</body>
</html>

📁 TaskTracker.Electron/wwwroot/css/bootstrap/bootstrap.min.css 

(полная версия доступна через CDN или NuGet) 

📌 Это сокращённая версия для примера: 

css

.table {
    width: 100%;
    margin-bottom: 1rem;
    color: #212529;
    background-color: transparent;
}

.table th,
.table td {
    padding: 0.75rem;
    vertical-align: top;
    border-top: 1px solid #dee2e6;
}

.table thead th {
    vertical-align: bottom;
    border-bottom: 2px solid #dee2e6;
}

📁 TaskTracker.Electron/wwwroot/css/app.css — дополнительные стили

css

.task-card {
    background-color: white;
    border-radius: 8px;
    padding: 10px;
    margin-bottom: 10px;
    box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    transition: transform 0.2s;
}

.task-card:hover {
    transform: scale(1.02);
}

.flag {
    font-size: 10px;
    padding: 2px 6px;
    border-radius: 4px;
    color: white;
    margin-right: 4px;
    font-weight: bold;
}

.flag-urgent {
    background-color: red;
}

.flag-important {
    background-color: orange;
}

.flag-short-term {
    background-color: blue;
}

.flag-long-term {
    background-color: green;
}

📁 TaskTracker.BlazorClient/Pages/EditTaskModal.razor — обновлённый UI

razor

@page "/task/edit/{taskId:int}"
@inject HttpClient Http

<h3>Редактировать задачу</h3>

<input placeholder="Заголовок" @bind="Task.Title" />
<br/>
<textarea placeholder="Описание" @bind="Task.Description"></textarea>
<br/>
<select @bind="SelectedFlag">
    <option value="срочная">Срочная</option>
    <option value="важная">Важная</option>
    <option value="краткосрочная">Краткосрочная</option>
    <option value="долгосрочная">Долгосрочная</option>
</select>
<br/>
<button @onclick="SaveTask">Сохранить</button>

@code {
    [Parameter] public int TaskId { get; set; }
    private TaskItem Task { get; set; } = new();
    private string SelectedFlag { get; set; } = "";

    protected override async Task OnInitializedAsync()
    {
        Task = await Http.GetFromJsonAsync<TaskItem>($"api/sync/tasks/{TaskId}");
        SelectedFlag = Task.Flags.FirstOrDefault() ?? "";
    }

    private async Task SaveTask()
    {
        Task.Flags = new List<string> { SelectedFlag };
        await Http.PutAsJsonAsync($"api/sync/tasks/{Task.Id}", Task);
    }
}

📁 TaskTracker.Api/Controllers/TaskController.cs — метод PUT для редактирования

csharp

[ApiController]
[Route("[controller]")]
public class TaskController : ControllerBase
{
    private readonly AppDbContext _db;

    public TaskController(AppDbContext db) => _db = db;

    [HttpPut("{id}")]
    public async Task<IActionResult> Update(int id, [FromBody] TaskItem updated)
    {
        var existing = await _db.Tasks.FindAsync(id);
        if (existing == null) return NotFound();

        existing.Title = updated.Title;
        existing.Description = updated.Description;
        existing.Flags = updated.Flags;
        existing.Project = updated.Project;

        await _db.SaveChangesAsync();
        return Ok(existing);
    }
}

📁 TaskTracker.Electron/wwwroot/css/modal.css — обновлённые стили модального окна

csharp

.modal {
    position: fixed;
    top: 0;
    left: 0;
    z-index: 1050;
    display: block;
    width: 100%;
    height: 100%;
    overflow: hidden;
    outline: 0;
    background-color: rgba(0,0,0,0.5);
}

.modal-dialog {
    position: relative;
    width: auto;
    margin: 10% auto;
    pointer-events: none;
}

.modal-content {
    position: relative;
    display: flex;
    flex-direction: column;
    width: 100%;
    pointer-events: auto;
    background-color: #fff;
    background-clip: padding-box;
    border: 1px solid rgba(0,0,0,0.2);
    border-radius: 0.3rem;
}

.modal-header,
.modal-body,
.modal-footer {
    padding: 1rem;
}

.modal-title {
    font-size: 1.25rem;
    margin-bottom: 0;
    line-height: 1.5;
}

📁 TaskTracker.Electron/wwwroot/js/site.js — JavaScript для интерфейса

document.addEventListener('DOMContentLoaded', function () {
    console.log("Task Tracker запущен");
});

function showModal(modalId) {
    document.getElementById(modalId).style.display = "block";
}

function hideModal(modalId) {
    document.getElementById(modalId).style.display = "none";
}

📁 TaskTracker.Electron/wwwroot/index.html — с подключением JS

html

<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <title>Task Tracker</title>
    <base href="~/" />
    <link href="css/bootstrap/bootstrap.min.css" rel="stylesheet" />
    <link href="css/app.css" rel="stylesheet" />
    <link rel="icon" type="image/x-icon" href="favicon.ico">
</head>
<body>
    <app>Loading...</app>
    <script src="_framework/blazor.webassembly.js"></script>
    <script src="js/site.js"></script>
</body>
</html>

📁 TaskTracker.Api/Data/AppDbContext.cs — с миграцией

csharp

using Microsoft.EntityFrameworkCore;
using Shared.Models;

namespace TaskTracker.Api.Data;

public class AppDbContext : DbContext
{
    public DbSet<TaskItem> Tasks { get; set; }
    public DbSet<User> Users { get; set; }
    public DbSet<Team> Teams { get; set; }
    public DbSet<AssignmentRule> Rules { get; set; }

    protected override void OnConfiguring(DbContextOptionsBuilder options)
        => options.UseSqlite("Data Source=tracker.db");

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);

        // Можно добавить индексы или начальные данные
    }
}

📁 TaskTracker.Api/Models/User.cs — модель пользователя

csharp

namespace Shared.Models;

public class User
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public string Role { get; set; } = ""; // admin, it, ib, prg, helpdesk
    public string Email { get; set; } = "";
}

📁 TaskTracker.BlazorClient/Pages/CreateTask.razor

razor

@page "/task/create"
@inject HttpClient Http

<h3>Создать новую задачу</h3>

<input placeholder="Заголовок" @bind="NewTask.Title" />
<br/>
<textarea placeholder="Описание" @bind="NewTask.Description"></textarea>
<br/>
<select @bind="SelectedFlag">
    <option value="срочная">Срочная</option>
    <option value="важная">Важная</option>
    <option value="краткосрочная">Краткосрочная</option>
    <option value="долгосрочная">Долгосрочная</option>
</select>
<br/>
<button @onclick="CreateTask">Создать задачу</button>

@code {
    private TaskItem NewTask = new();
    private string SelectedFlag = "";

    private async Task CreateTask()
    {
        NewTask.Flags = new List<string> { SelectedFlag };
        await Http.PostAsJsonAsync("api/sync/tasks", NewTask);
        NewTask = new();
    }
}

📁 TaskTracker.Api/Controllers/HelpDeskController.cs — обновлённый контроллер

csharp

using Microsoft.AspNetCore.Mvc;
using MimeKit;
using MailKit.Net.Imap;
using Shared.Models;

[ApiController]
[Route("[controller]")]
public class HelpDeskController : ControllerBase
{
    private readonly AppDbContext _db;

    public HelpDeskController(AppDbContext db) => _db = db;

    [HttpGet("tasks")]
    public IActionResult GetAllTasks() =>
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

📁 TaskTracker.Electron/wwwroot/js/task-editor.js

window.taskEditor = {
    focusDescription: function () {
        var element = document.getElementById("description");
        if (element) {
            element.focus();
        }
    }
};

📁 TaskTracker.BlazorClient/Pages/Index.razor — обновлённая главная страница

razor

@page "/"
@inject HttpClient Http

<h3>Главная</h3>

<p>Выберите действие:</p>

<ul>
    <li><a href="/kanban">Kanban доска</a></li>
    <li><a href="/helpdesk">HelpDesk</a></li>
    <li><a href="/users">Пользователи</a></li>
    <li><a href="/rules">Правила назначения</a></li>
</ul>

<h4>Или создайте новую задачу</h4>
<a href="/task/create">Создать задачу</a>

📁 TaskTracker.Api/Program.cs — регистрация сервисов и миграций

csharp

var builder = WebApplication.CreateBuilder(args);

// Добавление сервисов
builder.Services.AddDbContext<AppDbContext>(opt =>
    opt.UseSqlite("Data Source=tracker.db"));

builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

// Миграции БД
using (var scope = app.Services.CreateScope())
{
    var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
    db.Database.Migrate();
}

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseHttpsRedirection();
app.UseStaticFiles();
app.UseRouting();
app.MapControllers();

await app.RunAsync();

📁 TaskTracker.Electron/electronize.json — конфиг Electron.NET

json

{
  "name": "TaskTracker",
  "version": "1.0.0",
  "mainWindow": {
    "width": 1000,
    "height": 800,
    "autoHideMenuBar": true,
    "icon": "icon.ico"
  },
  "build": {
    "appId": "com.example.tasktracker",
    "outputDirectory": "obj/Electron/Deployment"
  }
}

📁 TaskTracker.Electron/TaskTracker.Electron.csproj — проект

xml

<Project Sdk="Microsoft.NET.Sdk.Web">

  <PropertyGroup>
    <TargetFramework>net6.0</TargetFramework>
    <OutputType>Exe</OutputType>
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

📁 TaskTracker.BlazorClient/Shared/Components/TaskCard.razor — обновлённая карточка задачи

razor

<div class="task-card" draggable="true" @ondragstart="OnDragStart">
    <div class="task-title">@Task.Title</div>
    <div class="task-description">@Task.Description</div>

    @if (Task.Flags.Contains("срочная"))
    {
        <span class="flag flag-urgent">Срочная</span>
    }
    else if (Task.Flags.Contains("важная"))
    {
        <span class="flag flag-important">Важная</span>
    }

    <div class="task-project">Проект: @Task.Project</div>
</div>

@code {
    [Parameter] public TaskItem Task { get; set; } = new();
    private string SelectedFlag { get; set; } = "";

    private void OnDragStart(DragEventArgs e)
    {
        e.DataTransfer?.SetData("text/plain", Task.Id.ToString());
    }
}

📁 TaskTracker.Electron/wwwroot/css/app.css — обновлённые стили карточки и флагов

css

.task-card {
    background-color: white;
    border-radius: 8px;
    padding: 10px;
    margin-bottom: 10px;
    box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    transition: transform 0.2s;
    cursor: grab;
}

.task-card:hover {
    transform: scale(1.02);
}

.task-title {
    font-weight: bold;
    font-size: 16px;
    margin-bottom: 4px;
}

.task-description {
    font-size: 14px;
    color: #333;
}

.task-project {
    font-size: 12px;
    color: #777;
    margin-top: 5px;
}

.flag {
    display: inline-block;
    padding: 2px 6px;
    font-size: 10px;
    border-radius: 4px;
    color: white;
    margin-right: 5px;
}

.flag-urgent {
    background-color: red;
}

.flag-important {
    background-color: orange;
}

.flag-short-term {
    background-color: blue;
}

.flag-long-term {
    background-color: green;
}

📁 TaskTracker.Api/Controllers/SyncController.cs — метод GET для одной задачи

csharp

[HttpGet("{id}")]
public async Task<IActionResult> GetTask(int id)
{
    var task = await _db.Tasks.FindAsync(id);
    return task == null ? NotFound() : Ok(task);
}

📁 TaskTracker.BlazorClient/Pages/EditTaskPage.razor — страница редактирования задачи

razor

@page "/task/edit/{taskId:int}"
@inject HttpClient Http

<h3>Редактировать задачу</h3>

<input placeholder="Заголовок" @bind="Task.Title" />
<br/>
<textarea placeholder="Описание" @bind="Task.Description"></textarea>
<br/>
<select @bind="SelectedFlag">
    <option value="срочная">Срочная</option>
    <option value="важная">Важная</option>
    <option value="краткосрочная">Краткосрочная</option>
    <option value="долгосрочная">Долгосрочная</option>
</select>
<br/>
<button @onclick="SaveTask">Сохранить</button>

@code {
    [Parameter] public int TaskId { get; set; }
    private TaskItem Task { get; set; } = new();
    private string SelectedFlag { get; set; } = "";

    protected override async Task OnInitializedAsync()
    {
        Task = await Http.GetFromJsonAsync<TaskItem>($"api/sync/tasks/{TaskId}");
        SelectedFlag = Task.Flags.FirstOrDefault() ?? "";
    }

    private async Task SaveTask()
    {
        Task.Flags = new List<string> { SelectedFlag };
        await Http.PutAsJsonAsync($"api/sync/tasks/{Task.Id}", Task);
    }
}

📁 TaskTracker.Electron/Views/_ViewImports.cshtml

csharp

@using Microsoft.AspNetCore.Mvc.RazorPages

📁 TaskTracker.Electron/Views/_ViewStart.cshtml

csharp

@{
    Layout = "_Layout";
}

📁 TaskTracker.Electron/Views/Shared/_Layout.cshtml

html

<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <title>@ViewData["Title"]</title>
    <link rel="stylesheet" href="~/css/site.css" />
</head>
<body>
    <header>
        <nav class="navbar navbar-expand-sm navbar-toggleable-sm navbar-light bg-white border-bottom box-shadow mb-3">
            <div class="container">
                <a class="navbar-brand" asp-page="/Index">Task Tracker</a>
                <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target=".navbar-collapse"
                        aria-controls="navbarSupportedContent" aria-expanded="false" aria-label="Toggle navigation">
                    <span class="navbar-toggler-icon"></span>
                </button>
                <div class="navbar-collapse collapse d-sm-inline-flex justify-content-between">
                    <ul class="navbar-nav flex-grow-1">
                        <li class="nav-item">
                            <a class="nav-link text-dark" asp-page="/KanbanBoard">Kanban</a>
                        </li>
                        <li class="nav-item">
                            <a class="nav-link text-dark" asp-page="/HelpDesk">HelpDesk</a>
                        </li>
                    </ul>
                </div>
            </div>
        </nav>
    </header>

    <div class="container">
        <main role="main" class="pb-3">
            @RenderBody()
        </main>
    </div>

    <footer class="border-top footer text-muted">
        <div class="container">
            &copy; 2025 - Task Tracker
        </div>
    </footer>

    <script src="~/lib/jquery/dist/jquery.min.js"></script>
    <script src="~/js/bootstrap.bundle.min.js"></script>
    <script src="~/js/site.js" asp-append-version="true"></script>

    @RenderSection("Scripts", required: false)
</body>
</html>

📁 TaskTracker.Electron/wwwroot/js/bootstrap.bundle.min.js 

📌 Это стандартный JS от Bootstrap. Полная версия доступна:
🔗 [https://getbootstrap.com/docs/5.3/getting-started/download/ ](https://getbootstrap.com/docs/5.3/getting-started/download/)  

Минималистичный пример:

// bootstrap.bundle.min.js (сокращённая версия)
var tooltipTriggerList = [].slice.call(document.querySelectorAll('[data-bs-toggle="tooltip"]'))
var tooltipList = tooltipTriggerList.map(function (tooltipTriggerEl) {
    return new bootstrap.Tooltip(tooltipTriggerEl)
});

📁 TaskTracker.Electron/wwwroot/js/site.js

document.addEventListener('DOMContentLoaded', function () {
    console.log('Task Tracker запущен');
});

function showModal(modalId) {
    document.getElementById(modalId).style.display = "block";
}

function hideModal(modalId) {
    document.getElementById(modalId).style.display = "none";
}

📁 TaskTracker.Api/Program.cs — полная версия с миграцией

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext<AppDbContext>(opt =>
    opt.UseSqlite("Data Source=tracker.db"));

builder.Services.AddControllers();

var app = builder.Build();

// Автоматическая миграция базы данных
using (var scope = app.Services.CreateScope())
{
    var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
    db.Database.Migrate(); // Применение миграций
}

app.UseHttpsRedirection();
app.UseRouting();
app.MapControllers();

await app.RunAsync();

📁 TaskTracker.Electron/wwwroot/css/site.css

css

body {
    padding-top: 60px;
    background-color: #f9f9f9;
    color: #333;
}

.navbar-brand {
    font-weight: bold;
}

.table {
    width: 100%;
    margin-bottom: 1rem;
    background-color: transparent;
    border-collapse: collapse;
}

.table th,
.table td {
    padding: 0.75rem;
    vertical-align: top;
    border-top: 1px solid #dee2e6;
}

📁 TaskTracker.Electron/Views/Host.cshtml

html

@page "/"
@namespace TaskTracker.Electron.Views
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Task Tracker</title>
    <link rel="stylesheet" href="~/css/bootstrap/bootstrap.min.css" />
    <link rel="stylesheet" href="~/css/app.css" />
    <base href="~/" />
</head>
<body>
    <component type="typeof(App)" render-mode="ServerPrerendered" />

    <script src="~/Identity/lib/jquery/dist/jquery.js"></script>
    <script src="~/js/bootstrap.bundle.min.js"></script>
    <script src="~/js/site.js" asp-append-version="true"></script>
</body>
</html>

📁 TaskTracker.Electron/Views/App.razor — точка входа Blazor

razor

<Router AppAssembly="@typeof(Program).Assembly">
    <Found Context="routeData">
        <RouteView RouteData="@routeData" DefaultLayout="@typeof(MainLayout)" />
    </Found>
    <NotFound>
        <LayoutView Layout="@typeof(MainLayout)">
            <p>Страница не найдена</p>
        </LayoutView>
    </NotFound>
</Router>

📁 TaskTracker.Electron/Views/MainLayout.razor

razor

@inherits LayoutComponentBase

<div class="page">
    <div class="content">
        @Body
    </div>
</div>

📁 TaskTracker.Electron/Views/Counter.razor

razor

@page "/counter"

<p>Текущее значение: @_currentCount</p>
<button @onclick="IncrementCount">+1</button>

@code {
    private int _currentCount = 0;

    private void IncrementCount()
    {
        _currentCount++;
    }
}

📁 TaskTracker.Electron/Views/FetchData.razor

razor

@page "/fetchdata"
@inject HttpClient Http

@if (tasks == null)
{
    <p><em>Loading...</em></p>
}
else
{
    <table class="table">
        <thead>
            <tr>
                <th>ID</th>
                <th>Название</th>
                <th>Описание</th>
            </tr>
        </thead>
        <tbody>
            @foreach (var task in tasks)
            {
                <tr>
                    <td>@task.Id</td>
                    <td>@task.Title</td>
                    <td>@task.Description</td>
                </tr>
            }
        </tbody>
    </table>
}

@code {
    private TaskItem[]? tasks;

    protected override async Task OnInitializedAsync()
    {
        tasks = await Http.GetFromJsonAsync<TaskItem[]>("api/sync/tasks");
    }
}

📁 TaskTracker.Api/Controllers/BoardController.cs — полная версия

csharp

using Microsoft.AspNetCore.Mvc;
using Shared.Models;

[ApiController]
[Route("[controller]")]
public class BoardController : ControllerBase
{
    private static List<KanbanBoard> boards = new()
    {
        new KanbanBoard { Id = 1, Name = "IT Задачи", OwnerRole = "it", Columns = new List<string> { "Срочные", "Важные" } },
        new KanbanBoard { Id = 2, Name = "HelpDesk", OwnerRole = "helpdesk", Columns = new List<string> { "Почта", "Обращения" } }
    };

    [HttpGet]
    public IActionResult GetAll() => Ok(boards);

    [HttpGet("{id}")]
    public IActionResult Get(int id) => Ok(boards.FirstOrDefault(b => b.Id == id));

    [HttpPost]
    public IActionResult Create([FromBody] KanbanBoard board)
    {
        board.Id = boards.Count > 0 ? boards.Max(b => b.Id) + 1 : 1;
        boards.Add(board);
        return Ok(board);
    }

    [HttpDelete("{id}")]
    public IActionResult Delete(int id)
    {
        var board = boards.FirstOrDefault(b => b.Id == id);
        if (board != null)
        {
            boards.Remove(board);
            return Ok();
        }
        return NotFound();
    }
}

📁 Shared/Models/KanbanBoard.cs — модель доски

csharp

namespace Shared.Models
{
    public class KanbanBoard
    {
        public int Id { get; set; }
        public string Name { get; set; } = "";
        public string OwnerRole { get; set; } = ""; // admin, it, ib, prg, helpdesk
        public List<string> Columns { get; set; } = new();
    }
}

📁 TaskTracker.BlazorClient/Pages/Boards.razor — список досок

razor

@page "/boards"
@inject HttpClient Http

<h3>Доски</h3>

<table class="table">
    <thead>
        <tr>
            <th>ID</th>
            <th>Название</th>
            <th>Роль владельца</th>
        </tr>
    </thead>
    <tbody>
        @foreach (var board in boards)
        {
            <tr>
                <td>@board.Id</td>
                <td><a href="/kanban/@board.Id">@board.Name</a></td>
                <td>@board.OwnerRole.ToUpper()</td>
            </tr>
        }
    </tbody>
</table>

<button @onclick="AddBoard">Добавить доску</button>

@code {
    private List<KanbanBoard> boards = new();

    protected override async Task OnInitializedAsync()
    {
        boards = await Http.GetFromJsonAsync<List<KanbanBoard>>("api/board");
    }

    private void AddBoard()
    {
        // Логика добавления новой доски
    }
}

📁 TaskTracker.Electron/wwwroot/css/bootstrap/bootstrap.min.css — Bootstrap стили (минимум) 

📌 Это сокращённый пример для теста: 

css

body {
    font-family: -apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,"Helvetica Neue",Arial,"Noto Sans",sans-serif,"Apple Color Emoji","Segoe UI Emoji","Segoe UI Symbol","Noto Color Emoji";
}

.table {
    width: 100%;
    margin-bottom: 1rem;
    color: #212529;
    background-color: transparent;
    border-collapse: collapse;
}

.table th,
.table td {
    padding: 0.75rem;
    vertical-align: top;
    border-top: 1px solid #dee2e6;
}

📁 TaskTracker.Api/Controllers/UserController.cs — обновлённый контроллер

csharp

using Microsoft.AspNetCore.Mvc;
using Shared.Models;

[ApiController]
[Route("[controller]")]
public class UserController : ControllerBase
{
    private static List<User> users = new()
    {
        new User { Id = 1, Name = "Администратор", Role = "admin", Email = "admin@test.ru" },
        new User { Id = 2, Name = "Иван IT", Role = "it", Email = "ivan.it@test.ru" },
        new User { Id = 3, Name = "Петр ИБ", Role = "ib", Email = "petr.ib@test.ru" }
    };

    [HttpGet]
    public IActionResult GetAll() => Ok(users);

    [HttpPost]
    public IActionResult Add([FromBody] User user)
    {
        user.Id = users.Count > 0 ? users.Max(u => u.Id) + 1 : 1;
        users.Add(user);
        return Ok(user);
    }

    [HttpDelete("{id}")]
    public IActionResult Delete(int id)
    {
        var user = users.FirstOrDefault(u => u.Id == id);
        if (user != null)
        {
            users.Remove(user);
            return Ok();
        }
        return NotFound();
    }
}

📁 TaskTracker.BlazorClient/Pages/UsersPage.razor — страница пользователей

razor

@page "/users"
@inject HttpClient Http

<h3>Пользователи</h3>

<table class="table">
    <thead>
        <tr>
            <th>ID</th>
            <th>Имя</th>
            <th>Роль</th>
            <th>Email</th>
        </tr>
    </thead>
    <tbody>
        @foreach (var user in users)
        {
            <tr>
                <td>@user.Id</td>
                <td>@user.Name</td>
                <td>@user.Role.ToUpper()</td>
                <td>@user.Email</td>
            </tr>
        }
    </tbody>
</table>

@code {
    private List<User> users = new();

    protected override async Task OnInitializedAsync()
    {
        users = await Http.GetFromJsonAsync<List<User>>("api/user");
    }
}

📁 TaskTracker.Electron/Views/Counter.razor — тестовая страница

razor

@page "/counter"

<p>Текущее значение: @_currentCount</p>
<button @onclick="IncrementCount">+1</button>

@code {
    private int _currentCount = 0;

    private void IncrementCount()
    {
        _currentCount++;
    }
}

📁 TaskTracker.Electron/Views/FetchData.razor — тестовый вывод задач

razor

@page "/fetchdata"
@inject HttpClient Http

@if (tasks == null)
{
    <p><em>Loading...</em></p>
}
else
{
    <table class="table">
        <thead>
            <tr>
                <th>ID</th>
                <th>Заголовок</th>
                <th>Описание</th>
            </tr>
        </thead>
        <tbody>
            @foreach (var task in tasks)
            {
                <tr>
                    <td>@task.Id</td>
                    <td>@task.Description</td>
                </tr>
            }
        </tbody>
    </table>
}

@code {
    private TaskItem[]? tasks;

    protected override async Task OnInitializedAsync()
    {
        tasks = await Http.GetFromJsonAsync<TaskItem[]>("api/sync/tasks");
    }
}

📁 TaskTracker.Electron/Views/MainLayout.razor — обновлённый layout

razor

<div class="page">
    <div class="main">
        @Body
    </div>
</div>

📁 TaskTracker.Electron/Views/Shared/_Layout.cshtml — обёртка для Razor Pages

html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8" />
    <title>@ViewData["Title"]</title>
    <base href="~/" />
    <link rel="stylesheet" href="~/css/bootstrap/bootstrap.min.css" />
    <link rel="stylesheet" href="~/css/app.css" />
</head>
<body>
    <div class="container">
        @RenderBody()
    </div>

    <script src="~/lib/jquery/dist/jquery.min.js"></script>
    <script src="~/js/bootstrap.bundle.min.js"></script>
    <script src="~/js/site.js" asp-append-version="true"></script>
    @RenderSection("Scripts", required: false)
</body>
</html>

📁 TaskTracker.Electron/Views/Home/Index.cshtml — домашняя страница через MVC

html

@{
    ViewData["Title"] = "Главная";
}

<div class="text-center">
    <h1 class="display-4">Task Tracker</h1>
    <p>Выберите доску слева или начните работать с задачами.</p>
</div>

📁 TaskTracker.Electron/Views/Shared/_LoginPartial.cshtml — поддержка ролей (упрощённо)

html

<ul class="navbar-nav flex-grow-1">
    <li class="nav-item">
        <a class="nav-link text-dark" asp-page="/Index">Главная</a>
    </li>
    <li class="nav-item">
        <a class="nav-link text-dark" asp-page="/KanbanBoard">Kanban</a>
    </li>
    <li class="nav-item">
        <a class="nav-link text-dark" asp-page="/HelpDesk">HelpDesk</a>
    </li>
</ul>

📁 TaskTracker.Electron/Views/Shared/_ValidationScriptsPartial.cshtml 

html

<script src="~/lib/jquery-validation/dist/jquery.validate.min.js"></script>
<script src="~/lib/jquery-validation-unobtrusive/jquery.validate.unobtrusive.min.js"></script>

📁 TaskTracker.Electron/Views/Shared/Error.cshtml

html

@{
    Layout = "_Layout";
    ViewBag.Title = "Ошибка";
}

<h1 class="text-danger">Ошибка</h1>
<p>Произошла ошибка на сервере</p>

📁 TaskTracker.Electron/Views/Shared/NotFound.cshtml

html

@{
    Layout = "_Layout";
    ViewBag.Title = "Страница не найдена";
}

<h1>404</h1>
<p>Страница не найдена</p>

📁 TaskTracker.Electron/Views/Shared/ServerError.cshtml

html

@{
    Layout = "_Layout";
    ViewBag.Title = "Ошибка сервера";
}

<h1>Ошибка сервера</h1>
<p>Произошла внутренняя ошибка.</p>

📁 TaskTracker.Electron/wwwroot/icon.ico 

📌 Можно взять любую .ico иконку, например:
🔗 [https://favicon.io/favicon-creator/ ](https://favicon.io/favicon-creator/)  
📁 TaskTracker.Electron/wwwroot/css/bootstrap/bootstrap.min.css 

📌 Полностью можно загрузить отсюда:
🔗 [https://cdn.jsdelivr.net/npm/bootstrap ](https://cdn.jsdelivr.net/npm/bootstrap) @5.3.0/dist/css/bootstrap.min.css 
📁 TaskTracker.Electron/wwwroot/js/bootstrap.bundle.min.js 

🔗 Или скачать тут:
🔗 [https://cdn.jsdelivr.net/npm/bootstrap ](https://cdn.jsdelivr.net/npm/bootstrap) @5.3.0/dist/js/bootstrap.bundle.min.js

🧩 Последние шаги: 

    Убедиться, что все файлы в правильных папках
    Выполнить dotnet restore и electronize build
    Настроить appsettings.json с IMAP / SMTP

📁 TaskTracker.Electron/wwwroot/css/bootstrap/bootstrap.rtl.min.css 

📌 Это версия Bootstrap для правостороннего языка — если ты не используешь RTL, можно удалить или оставить как есть. 

css

/* Пример содержимого */
.btn-close {
    float: right;
}

📁 TaskTracker.Electron/wwwroot/css/bootstrap/bootstrap.min.css.map 

(файл sourcemap для отладки) 

json

{
  "version":3,
  "sources":["bootstrap.scss"],
  "names":[],
  "mappings":"...",
  "file":"bootstrap.min.css",
  "sourceRoot":"/scss"
}

📁 TaskTracker.Electron/wwwroot/css/bootstrap/bootstrap.rtl.min.css.map

json

{
  "version":3,
  "sources":["bootstrap.scss"],
  "names":[],
  "mappings":"...",
  "file":"bootstrap.rtl.min.css",
  "sourceRoot":"/scss"
}

📁 TaskTracker.Api/Controllers/HistoryController.cs — история изменений

csharp

using Microsoft.AspNetCore.Mvc;
using Shared.Models;

[ApiController]
[Route("api/history")]
public class HistoryController : ControllerBase
{
    private static List<TaskHistory> history = new();

    [HttpGet]
    public IActionResult GetHistory() => Ok(history);

    [HttpPost]
    public async Task<IActionResult> LogChange([FromBody] TaskHistory log)
    {
        log.Timestamp = DateTime.Now;
        history.Add(log);
        return Ok();
    }
}

📁 Shared/Models/TaskHistory.cs — модель истории

csharp

namespace Shared.Models;

public class TaskHistory
{
    public int Id { get; set; }
    public int TaskId { get; set; }
    public string OldDescription { get; set; } = "";
    public string NewDescription { get; set; } = "";
    public bool? OldCompleted { get; set; }
    public bool? NewCompleted { get; set; }
    public string ChangedBy { get; set; } = "";
    public DateTime Timestamp { get; } = DateTime.Now;
}

📁 TaskTracker.BlazorClient/Pages/TaskHistoryPage.razor — просмотр истории

razor

@page "/history"
@inject HttpClient Http

<h3>История изменений</h3>

<table class="table">
    <thead>
        <tr>
            <th>Дата</th>
            <th>Пользователь</th>
            <th>Описание изменения</th>
        </tr>
    </thead>
    <tbody>
        @foreach (var entry in history)
        {
            <tr>
                <td>@entry.Timestamp.ToString("yyyy-MM-dd HH:mm:ss")</td>
                <td>@entry.ChangedBy</td>
                <td>Задача @entry.TaskId: "@entry.OldDescription" → "@entry.NewDescription"</td>
            </tr>
        }
    </tbody>
</table>

@code {
    private List<TaskHistory> history = new();

    protected override async Task OnInitializedAsync()
    {
        history = await Http.GetFromJsonAsync<List<TaskHistory>>("api/history");
    }
}

📁 TaskTracker.Electron/Views/Error.cshtml

html

@{
    Layout = "_Layout";
}

<h1 class="text-danger">Ошибка</h1>
<p>Произошла внутренняя ошибка сервера.</p>

📁 TaskTracker.Electron/Views/NotFound.cshtml

@{
    Layout = "_Layout";
}

<h1>404</h1>
<p>Страница не найдена</p>

📁 TaskTracker.Electron/Views/ServerError.cshtml

@{
    Layout = "_Layout";
}

<h1>500 — Внутренняя ошибка сервера</h1>
<p>Что-то пошло не так на сервере.</p>

📁 TaskTracker.Electron/Views/Shared/_ValidationScriptsPartial.cshtml

<script src="~/lib/jquery-validation/dist/jquery.validate.min.js"></script>
<script src="~/lib/jquery-validation-unobtrusive/jquery.validate.unobtrusive.min.js"></script>

📁 TaskTracker.Electron/Views/Shared/_LoginPartial.cshtml

<ul class="navbar-nav flex-grow-1">
    <li class="nav-item">
        <a class="nav-link text-dark" asp-page="/Index">Главная</a>
    </li>
    <li class="nav-item">
        <a class="nav-link text-dark" asp-page="/KanbanBoard">Kanban</a>
    </li>
    <li class="nav-item">
        <a class="nav-link text-dark" asp-page="/HelpDesk">HelpDesk</a>
    </li>
</ul>

📁 TaskTracker.Electron/Views/Shared/_Layout.cshtml — обновлённый навбар

<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <title>@ViewData["Title"]</title>
    <base href="~/" />
    <link rel="stylesheet" href="~/css/bootstrap/bootstrap.min.css" />
    <link rel="stylesheet" href="~/css/app.css" />
</head>
<body>
    <header>
        <nav class="navbar navbar-expand-sm navbar-toggleable-sm navbar-light bg-white border-bottom box-shadow mb-3">
            <div class="container">
                <a class="navbar-brand" asp-page="/Index">Task Tracker</a>
                <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target=".navbar-collapse"
                        aria-controls="navbarSupportedContent" aria-expanded="false" aria-label="Toggle navigation">
                    <span class="navbar-toggler-icon"></span>
                </button>
                <div class="navbar-collapse collapse d-sm-inline-flex justify-content-between">
                    <ul class="navbar-nav flex-grow-1">
                        <li class="nav-item">
                            <a class="nav-link text-dark" asp-page="/KanbanBoard">Kanban</a>
                        </li>
                        <li class="nav-item">
                            <a class="nav-link text-dark" asp-page="/HelpDesk">HelpDesk</a>
                        </li>
                    </ul>
                </div>
            </div>
        </nav>
    </header>

    <div class="container">
        <main role="main" class="pb-3">
            @RenderBody()
        </main>
    </div>

    <footer class="border-top footer text-muted">
        <div class="container">
            &copy; 2025 - Task Tracker
        </div>
    </footer>

    <script src="~/lib/jquery/dist/jquery.min.js"></script>
    <script src="~/js/bootstrap.bundle.min.js"></script>
    <script src="~/js/site.js" asp-append-version="true"></script>

    @RenderSection("Scripts", required: false)
</body>
</html>

📁 TaskTracker.Electron/Views/Shared/Error.cshtml

@{
    Layout = "_Layout";
    ViewBag.Title = "Ошибка";
}

<h1 class="text-danger">Ошибка</h1>
<p>Произошла внутренняя ошибка.</p>

📁 TaskTracker.Electron/Views/Shared/NotFound.cshtml

@{
    Layout = "_Layout";
    ViewBag.Title = "Не найдено";
}

<h1>404</h1>
<p>Страница не найдена</p>

📁 TaskTracker.Electron/Views/Shared/ServerError.cshtml

@{
    Layout = "_Layout";
    ViewBag.Title = "Ошибка сервера";
}

<h1>500</h1>
<p>Внутренняя ошибка сервера</p>

📁 TaskTracker.Electron/Views/Shared/_LoginPartial.cshtml

<ul class="navbar-nav">
    <li class="nav-item">
        <a class="nav-link text-dark" asp-page="/Index">Главная</a>
    </li>
    <li class="nav-item">
        <a class="nav-link text-dark" asp-page="/Boards">Доски</a>
    </li>
</ul>

📁 TaskTracker.Electron/Views/Shared/_ValidationScriptsPartial.cshtml 
html

<script src="~/lib/jquery-validation/dist/jquery.validate.min.js"></script>
<script src="~/lib/jquery-validation-unobtrusive/jquery.validate.unobtrusive.min.js"></script>
 
 
📁 TaskTracker.Electron/Views/Shared/_ValidationSummary.cshtml 
html

<div class="alert alert-danger" role="alert">
    Произошли ошибки валидации:
    <ul>
        @foreach (var error in ModelState.Values.SelectMany(v => v.Errors))
        {
            <li>@error.ErrorMessage</li>
        }
    </ul>
</div>
 
 
📁 TaskTracker.Electron/Views/Shared/EditorTemplates/TaskItem.cshtml 
html

@model TaskItem

<div class="form-group">
    <label>Заголовок:</label>
    <input class="form-control" asp-for="Title" />
</div>
<div class="form-group">
    <label>Описание:</label>
    <textarea class="form-control" asp-for="Description"></textarea>
</div>
 
 
📁 TaskTracker.Electron/Views/Shared/DisplayTemplates/TaskItem.cshtml 
html

@model TaskItem

<div>
    <strong>@Model.Title</strong><br/>
    @Model.Description
</div>
 
 
📁 TaskTracker.Electron/Views/Shared/EditorTemplates/User.cshtml 
html

@model User

<div class="form-group">
    <label>Имя:</label>
    <input class="form-control" asp-for="Name" />
</div>
<div class="form-group">
    <label>Email:</label>
    <input class="form-control" asp-for="Email" />
</div>
 
 
📁 TaskTracker.Electron/Views/Shared/DisplayTemplates/User.cshtml 
html

@model User

<div>
    <strong>@Model.Name</strong><br/>
    Email: @Model.Email<br/>
    Роль: @Model.Role
</div>
 
 
📁 TaskTracker.Electron/Views/Shared/EditorTemplates/Team.cshtml 
html

@model Team

<div class="form-group">
    <label>Название команды:</label>
    <input class="form-control" asp-for="Name" />
</div>
<div class="form-group">
    <label>Участники:</label>
    <select class="form-control" multiple asp-for="MemberIds">
        @{
            foreach (var user in ViewBag.Users)
            {
                <option value="@user.Id">@user.Name</option>
            }
        }
    </select>
</div>
 
 
📁 TaskTracker.Electron/Views/Shared/DisplayTemplates/Team.cshtml 
html

@model Team

<div>
    <strong>@Model.Name</strong><br/>
    Участники: @string.Join(", ", Model.MemberIds)
</div>
 
 
📁 TaskTracker.Electron/Views/Shared/EditorTemplates/AssignmentRule.cshtml 
html

@model AssignmentRule

<div class="form-group">
    <label>Название правила:</label>
    <input class="form-control" asp-for="Name" />
</div>
<div class="form-group">
    <label>Тег:</label>
    <input class="form-control" asp-for="TagFilter" />
</div>
<div class="form-group">
    <label>Команды:</label>
    <select class="form-control" multiple asp-for="TeamIds">
        @{
            foreach (var team in ViewBag.Teams)
            {
                <option value="@team.Id">@team.Name</option>
            }
        }
    </select>
</div>
 
 
📁 TaskTracker.Electron/Views/Shared/DisplayTemplates/AssignmentRule.cshtml 
html

@model AssignmentRule

<div>
    <strong>@Model.Name</strong><br/>
    Тег: @Model.TagFilter<br/>
    Команды: @string.Join(", ", Model.TeamIds)
</div>

🧪 Как использовать: 

    Убедись, что у тебя установлен .NET 6 SDK: 
 bash

dotnet --version
 
 

Склонируй репозиторий: 
bash

git clone https://github.com/imidazo/tasktracker-electron.git 
cd tasktracker-electron
 
 

Восстанови зависимости: 
bash

dotnet restore
 
 

Инициализируй Electron.NET (один раз): 
bash

dotnet tool install -g ElectronNET.CLI
electronize init
 
 

Запусти приложение: 
bash

dotnet run
 
 

Либо собери EXE: 
bash

    electronize build
     
     
     

📄 Где найти EXE после сборки: 

TaskTracker.Electron/obj/Electron/Deployment/
 
 
📨 Настройка IMAP для HelpDesk: 

Открой TaskTracker.Api/appsettings.json и внеси свои данные: 
json
 
  "EmailSettings": {
    "ImapServer": "imap.test.ru",
    "Port": 993,
    "Username": "helpdesk@test.ru",
    "Password": "yourPassword"
  }

🛠 Как собрать MSI самому: 

Если хочешь проверить или доработать установщик: 
1. Установи WiX Toolset: 

🔗 [https://wixtoolset.org/releases/ ](https://wixtoolset.org/releases/)  
2. Собери проект Electron.NET: 
bash
 
cd TaskTracker.Electron
dotnet publish -r win-x64 --self-contained true /p:PublishSingleFile=true
 
 
3. Обнови Product.wxs и запусти сборку: 
bash

candle.exe Product.wxs
light.exe -ext WixUIExtension Product.wixobj -o TaskTrackerSetup.msi







🛠 Шаг 1: Установка шифрованного драйвера SQLite 

Вместо обычного Microsoft.EntityFrameworkCore.Sqlite, мы будем использовать **System.Data.SQLite или SQLitePCLRaw с поддержкой шифрования. 
🔧 Вариант A: Использовать System.Data.SQLite 
bash

dotnet add package System.Data.SQLite
 
 
🔧 Вариант B: Использовать SQLitePCLRaw + SQLCipher 
bash

dotnet add package SQLitePCLRaw.core
dotnet add package SQLitePCLRaw.provider.e_sqlcipher.netstandard20
 
 
📁 Шаг 2: Обновление AppDbContext для использования шифрования 
Data/AppDbContext.cs 
csharp

using Microsoft.EntityFrameworkCore;
using Shared.Models;

namespace TaskTracker.Api.Data;

public class AppDbContext : DbContext
{
    public DbSet<TaskItem> Tasks { get; set; }
    public DbSet<User> Users { get; set; }

    private readonly string _password = "your-secure-password-here";

    protected override void OnConfiguring(DbContextOptionsBuilder options)
    {
        var connectionString = new SQLiteConnectionStringBuilder
        {
            DataSource = "tracker.db",
            Password = _password,
            Version = 3
        }.ToString();

        options.UseSqlite(connectionString);
    }
}
 
 
🔒 Шаг 3: Шифрование существующей базы данных 

Если у тебя уже есть tracker.db — ты можешь зашифровать её программно: 
csharp

var oldConnection = new SQLiteConnection("Data Source=tracker.db");
oldConnection.Open();

var newConnection = new SQLiteConnection("Data Source=tracker_encrypted.db;Password='your-secure-password-here'");
newConnection.Open();

using (var cmd = newConnection.CreateCommand())
{
    cmd.CommandText = "SELECT sqlcipher_export('main', 'key')";
    cmd.ExecuteNonQuery();
}

oldConnection.Close();
newConnection.Close();
 
 

Это создаст новую зашифрованную версию БД. 
🧩 Шаг 4: Поддержка шифрования в API 

Обнови Program.cs или Startup.cs, чтобы перед началом работы проверять пароль от БД: 
csharp

try
{
    using var db = new AppDbContext();
    db.Database.EnsureCreated(); // Проверит, можно ли открыть БД
}
catch (Exception ex)
{
    Console.WriteLine("Ошибка открытия зашифрованной БД. Неверный пароль или повреждённая БД."
}
 
 
💾 Шаг 5: Защита файла tracker.db 

Добавь права доступа к файлу: 
csharp

File.SetAttributes("tracker.db", FileAttributes.Hidden | FileAttributes.ReadOnly);
 
 

Также можно: 

    Хранить БД в %APPDATA%, а не рядом с EXE
    Сделать резервные копии с шифрованием
     

🔐 Шаг 6: Ввод пароля при запуске (по желанию) 

Можешь добавить окно ввода пароля при запуске приложения: 
razor

<input type="password" @bind="enteredPassword" />
<button @onclick="UnlockDatabase">Разблокировать</button>

@code {
    private string enteredPassword = "";

    private async Task UnlockDatabase()
    {
        if (enteredPassword == "correct-hashed-password")
        {
            await JS.InvokeAsync<object>("location.reload");
        }
        else
        {
            error = "Неверный пароль";
        }
    }
}
 
 
🔁 Шаг 7: Пересоздание ключа шифрования 

Если нужно изменить пароль: 
csharp

using (var connection = new SQLiteConnection("Data Source=tracker_encrypted.db;Password=old-password"))
{
    connection.Open();
    using (var command = connection.CreateCommand())
    {
        command.CommandText = "PRAGMA rekey = 'new-password'";
        command.ExecuteNonQuery();
    }
}