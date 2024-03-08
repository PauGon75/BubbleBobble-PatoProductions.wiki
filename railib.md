
#include <stdio.h>
#include <raylib.h>

//Windows size
#define WINDOW_WIDTH    1024
#define WINDOW_HEIGHT   768

//Velocities
#define PLAYER_SPEED    8
#define SCENE_SPEED     2
#define SHOOT_SPEED     16

//Maximum number of shots on screen
#define MAX_SHOTS       32
#define MAX_ENEMIES     10

//Entity struct definition
typedef struct Entity {
    Vector2 pos;
    int width, height;
    int speed;
    bool is_alive;
} Entity;

//Global variables
Entity player, shots[MAX_SHOTS], scene, player2, enemy[MAX_ENEMIES], shotsEnemy[MAX_SHOTS];
int idx_shot;   //next free position in the shots array
bool god_mode;
Texture img_background, img_player, img_shot, img_player2, img_enemy;

//Basic structure functions
void Setup();
bool Update();
void Render();
void Cleanup();

//Auxiliar functions
bool LoadTextures();
void UnloadTextures();

int main()
{
    Setup();
    while(!WindowShouldClose())
    {
        if(!Update()) break;
        Render();
    }
    Cleanup();

    return 0;
}

void Setup()
{
    //Initialise windows
    InitWindow(WINDOW_WIDTH, WINDOW_HEIGHT, "Spaceship: arrow keys + space, f1: god mode");

    //Load resources
    if (!LoadTextures())
    {
        printf("Failed to load textures\n");
        CloseWindow();
        return;
    }

    //Initialise player
    player.pos = { 20, WINDOW_HEIGHT / 2 };
    player.width = 104;
    player.height = 82;
    player.speed = PLAYER_SPEED;
    player.is_alive = true;

    //Initialise player
    player2.pos = { 20, WINDOW_HEIGHT / 3 };
    player2.width = 104;
    player2.height = 82;
    player2.speed = PLAYER_SPEED;
    player2.is_alive = true;

    for (int i = 0; i < MAX_ENEMIES; ++i) {
        enemy[i].pos = { 20, WINDOW_HEIGHT / 3 };
        enemy[i].width = 104;
        enemy[i].height = 82;
        enemy[i].speed = PLAYER_SPEED;
        enemy[i].is_alive = true;
    }
    
    

    //Initialise shots
    idx_shot = 0;
    for (int i = 0; i < MAX_SHOTS; ++i)
    {
        shots[i].is_alive = false;
    }
    //Initialise shots
    idx_shot = 0;
    for (int i = 0; i < MAX_SHOTS; ++i)
    {
        shotsEnemy[i].is_alive = false;
    }

    //Initialise scene
    scene.pos = { 0, 0 };
    scene.width = img_background.width;
    scene.height = WINDOW_HEIGHT;
    scene.speed = SCENE_SPEED;
    scene.is_alive = true;

    //Initialise control variables
    god_mode = false;

    //Set the target frame rate for the application
    SetTargetFPS(60);
}
bool LoadTextures()
{
    img_background = LoadTexture("images/background.png");
    if (img_background.id == 0) return false;
    img_player = LoadTexture("images/spaceship.png");
    if (img_player.id == 0) return false;
    img_player2 = LoadTexture("images/spaceship.png");
    if (img_player.id == 0) return false;
    img_shot = LoadTexture("images/shot.png");
    if (img_shot.id == 0) return false;
    img_enemy = LoadTexture("images/shot.png");
    if (img_shot.id == 0) return false;
    return true;
}

bool Update()
{
    int fx = 0, fy = 0;
    int fx2 = 0, fy2 = 0;

    //PROCESS INPUT

    if (IsKeyDown(KEY_ESCAPE))  return false;
    if (IsKeyPressed(KEY_F1))   god_mode = !god_mode;

    if (IsKeyDown(KEY_UP))          fy = -1;
    else if (IsKeyDown(KEY_DOWN))   fy = 1;
    if (IsKeyDown(KEY_LEFT))        fx = -1;
    else if (IsKeyDown(KEY_RIGHT))  fx = 1;

    if (IsKeyDown(KEY_W))          fy2 = -1;
    else if (IsKeyDown(KEY_S))   fy2 = 1;
    if (IsKeyDown(KEY_A))        fx2 = -1;
    else if (IsKeyDown(KEY_D))  fx2 = 1;

    if (IsKeyPressed(KEY_SPACE))
    {
        shots[idx_shot].pos = { player.pos.x + 29, player.pos.y + 3 };
        shots[idx_shot].width = 56;
        shots[idx_shot].height = 20;
        shots[idx_shot].speed = 10;
        shots[idx_shot].is_alive = true;
        idx_shot++;
        idx_shot = idx_shot % MAX_SHOTS;

        shots[idx_shot].pos = { player.pos.x + 29, player.pos.y + 59 };
        shots[idx_shot].width = 56;
        shots[idx_shot].height = 20;
        shots[idx_shot].speed = 10;
        shots[idx_shot].is_alive = true;
        idx_shot++;
        idx_shot %= MAX_SHOTS;
    }

    if (IsKeyPressed(KEY_Q))
    {
        shots[idx_shot].pos = { player2.pos.x + 29, player2.pos.y + 3 };
        shots[idx_shot].width = 56;
        shots[idx_shot].height = 20;
        shots[idx_shot].speed = 10;
        shots[idx_shot].is_alive = true;
        idx_shot++;
        idx_shot = idx_shot % MAX_SHOTS;


        shots[idx_shot].pos = { player2.pos.x + 82, player2.pos.y + 29 };
        shots[idx_shot].width = 56;
        shots[idx_shot].height = 20;
        shots[idx_shot].speed = 10;
        shots[idx_shot].is_alive = true;
        idx_shot++;
        idx_shot = idx_shot % MAX_SHOTS;

        shots[idx_shot].pos = { player2.pos.x + 29, player2.pos.y + 59 };
        shots[idx_shot].width = 56;
        shots[idx_shot].height = 20;
        shots[idx_shot].speed = 10;
        shots[idx_shot].is_alive = true;
        idx_shot++;
        idx_shot %= MAX_SHOTS;
    }
    //GAME LOGIC

    //Scene scroll
    scene.pos.x -= SCENE_SPEED;
    if (scene.pos.x <= -scene.width) scene.pos.x = 0;

    //Player movement
    player.pos.x += fx * PLAYER_SPEED;
    player.pos.y += fy * PLAYER_SPEED;
    if (player.pos.x >= WINDOW_WIDTH - 82)
    {
        player.pos.x = WINDOW_WIDTH - 82;
    }
    if (player.pos.y >= WINDOW_HEIGHT - 82)
    {
        player.pos.y = WINDOW_HEIGHT - 82;
    }
    if (player.pos.x < 0) {
        player.pos.x = 0;
    }
    if (player.pos.y < 0) {
        player.pos.y = 0;
    }
    player2.pos.x += fx2 * PLAYER_SPEED;
    player2.pos.y += fy2 * PLAYER_SPEED;
    if (player2.pos.x >= WINDOW_WIDTH - 82)
    {
        player2.pos.x = WINDOW_WIDTH - 82;
    }
    if (player2.pos.y >= WINDOW_HEIGHT - 82)
    {
        player2.pos.y = WINDOW_HEIGHT - 82;
    }
    if (player2.pos.x < 0) 
    {
        player2.pos.x = 0;
    }
    if (player2.pos.y < 0)
    {
        player2.pos.y = 0;
    }
    //enemy AI
    for (int i = 0; i < 10; ++i) {
        enemy[i].pos.x -= PLAYER_SPEED;
        if (enemy[i].pos.x <= 0) {
            enemy[i].is_alive = false;
        }
    }
    
    for (int i = 0; i < MAX_SHOTS; ++i)
    {
        if (shotsEnemy[i].is_alive)
        {
            shotsEnemy[i].pos.x += SHOOT_SPEED;
            if (shotsEnemy[i].pos.x > WINDOW_WIDTH)
                shotsEnemy[i].is_alive = false;
        }
    }
    
    //Shots management
    for (int i = 0; i < MAX_SHOTS; ++i)
    {
        if (shots[i].is_alive)
        {
            shots[i].pos.x += SHOOT_SPEED;
            if (shots[i].pos.x > WINDOW_WIDTH)
                shots[i].is_alive = false;
        }
    }


    return true;
}

void Render()
{
    Rectangle rect;

    BeginDrawing();
    ClearBackground(BLACK);

    //Scene
    DrawTexture(img_background, scene.pos.x, 0, WHITE);
    DrawTexture(img_background, scene.pos.x + scene.width, 0, WHITE);

    //Player
    DrawTexture(img_player, player.pos.x, player.pos.y, GOLD);
    if (god_mode)
    {
        rect = { player.pos.x, player.pos.y, (float)player.width, (float)player.height };
        DrawRectangleLinesEx(rect, 2, RED);
    }
    DrawTexture(img_player, player2.pos.x, player2.pos.y, BLUE);

    //enemy
    for (int i = 0; i < MAX_ENEMIES; ++i) {
        DrawTexture(img_enemy, 1000, 100 * i, RED);
        
    }

    //Shots
    for (int i = 0; i < MAX_SHOTS; ++i)
    {
        if (shots[i].is_alive)
        {
            DrawTexture(img_shot, shots[i].pos.x, shots[i].pos.y, WHITE);
            if (god_mode)
            {
                rect = { shots[i].pos.x, shots[i].pos.y, (float)shots[i].width, (float)shots[i].height };
                DrawRectangleLinesEx(rect, 2, RED);
            }
        }
    }

    EndDrawing();
}

void Cleanup()
{
    UnloadTextures();
}
void UnloadTextures()
{
    UnloadTexture(img_background);
    UnloadTexture(img_player);
    UnloadTexture(img_shot);
}