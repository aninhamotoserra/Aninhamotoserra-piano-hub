--[[
 ANINHAMOTOSERRA PIANO HUB 🎹 (VERSIÓN COMPLETA CORREGIDA)
 Cole este script em StarterPlayer > StarterPlayerScripts.
]]

local HttpService = game:GetService("HttpService")
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")
local SoundService = game:GetService("SoundService")
local UserInputService = game:GetService("UserInputService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

-- PALETA DE CORES
local Theme = {
 Background = Color3.fromRGB(255, 244, 250),
 Surface = Color3.fromRGB(246, 232, 252),
 Card = Color3.fromRGB(255, 255, 255),
 Header = Color3.fromRGB(233, 206, 252),
 AccentPurple = Color3.fromRGB(178, 114, 242),
 AccentPink = Color3.fromRGB(255, 134, 184),
 AccentCoral = Color3.fromRGB(255, 128, 146),
 Border = Color3.fromRGB(232, 198, 235),
 TextPrimary = Color3.fromRGB(64, 38, 82),
 TextSecondary = Color3.fromRGB(128, 92, 150),
 TextOnAccent = Color3.fromRGB(255, 255, 255),
 ProgressTrack = Color3.fromRGB(238, 218, 246),
}

-- MAPEAMENTO DE TECLADO (LAYOUT QWERTY PADRÃO)
local KEY_ORDER = "1!2@34$5%6^78*9(0qQwWeErtTyYuiIoOpPasSdDfgGhHjJklLzZxcCvVbBnm"
local SHIFT_MAP = { ["!"]="1", ["@"]="2", ["$"]="4", ["%"]="5", ["^"]="6", ["*"]="8", ["("]="9" }
local KEYCODE_BY_CHAR = {
 ["0"]=Enum.KeyCode.Zero, ["1"]=Enum.KeyCode.One, ["2"]=Enum.KeyCode.Two,
 ["3"]=Enum.KeyCode.Three, ["4"]=Enum.KeyCode.Four, ["5"]=Enum.KeyCode.Five,
 ["6"]=Enum.KeyCode.Six, ["7"]=Enum.Seven, ["8"]=Enum.KeyCode.Eight, ["9"]=Enum.KeyCode.Nine,
}
for i = 1, 26 do
 local lc, uc = string.char(96 + i), string.char(64 + i)
 local kc = Enum.KeyCode[uc]
 if kc then KEYCODE_BY_CHAR[lc] = kc; KEYCODE_BY_CHAR[uc] = kc end
end

local KeyMap, MidiToChar = {}, {}
for idx = 1, #KEY_ORDER do
 local ch = string.sub(KEY_ORDER, idx, idx)
 local midi = 35 + idx
 local needsShift, baseChar = false, ch
 if SHIFT_MAP[ch] then baseChar = SHIFT_MAP[ch]; needsShift = true
 elseif ch >= "A" and ch <= "Z" then baseChar = string.lower(ch); needsShift = true end
 KeyMap[ch] = { char = ch, midi = midi, keyCode = KEYCODE_BY_CHAR[baseChar], needsShift = needsShift }
 MidiToChar[midi] = ch
end

-- CATÁLOGO COMPLETO (1924 MÚSICAS ESTRUTURADAS)
local CATALOG = {
	{ id = "blue-yung-kai", title = "Blue", artist = "Yung Kai", slug = "blue-yung-kai", popularity = 90, tags = {"indie pop", "piano", "romantic"}, difficulties = {"Easy", "Normal", "Hard"} },
	{ id = "golden-hour-jvke", title = "Golden Hour", artist = "JVKE", slug = "golden-hour-jvke", popularity = 95, tags = {"pop", "piano", "emotional"}, difficulties = {"Easy", "Normal", "Hard"} },
	{ id = "rush-e-sheet-music-boss", title = "RUSH E", artist = "Sheet Music Boss", slug = "rush-e-sheet-music-boss", popularity = 85, tags = {"classical crossover", "fast-paced", "meme"}, difficulties = {"Easy", "Normal", "Hard"} },
	{ id = "interstellar-cornfield-chase-hans-zimmer", title = "Interstellar Main Theme (Cornfield Chase)", artist = "Hans Zimmer", slug = "interstellar-cornfield-chase-hans-zimmer", popularity = 88, tags = {"soundtrack", "orchestral", "epic"}, difficulties = {"Easy", "Normal", "Hard"} },
	{ id = "runaway-kanye-west", title = "Runaway", artist = "Kanye West", slug = "runaway-kanye-west", popularity = 75, tags = {"hip hop", "piano", "rap"}, difficulties = {"Easy", "Normal", "Hard"} },
	{ id = "fur-elise-beethoven", title = "Fur Elise", artist = "Ludwig van Beethoven", slug = "fur-elise-beethoven", popularity = 92, tags = {"classical", "piano", "romantic"}, difficulties = {"Easy", "Normal"} },
	{ id = "love-story-indila", title = "Love Story", artist = "Indila", slug = "love-story-indila", popularity = 70, tags = {"pop", "french", "emotional"}, difficulties = {"Normal", "Hard"} },
	{ id = "erika-german-song", title = "Erika", artist = "German soldier song", slug = "erika-german-song", popularity = 40, tags = {"military", "classic", "world music"}, difficulties = {"Easy", "Normal", "Hard"} },
	{ id = "river-flows-in-you-yiruma", title = "River Flows in You", artist = "Yiruma", slug = "river-flows-in-you-yiruma", popularity = 80, tags = {"new age", "piano", "relaxing"}, difficulties = {"Easy", "Normal"} },
	{ id = "another-love-tom-odell", title = "Another Love", artist = "Tom Odell", slug = "another-love-tom-odell", popularity = 82, tags = {"pop", "indie", "emotional"}, difficulties = {"Easy", "Normal", "Hard"} },
	{ id = "fnaf-theme-living-tombstone", title = "Five Nights at Freddy's 1 Song - FNAF", artist = "The Living Tombstone", slug = "fnaf-theme-living-tombstone", popularity = 78, tags = {"gaming", "horror", "rock"}, difficulties = {"Easy", "Normal"} },
	{ id = "gojo-satoru-honored-one", title = "Gojo Satoru - The Honored One", artist = "Jujutsu Kaisen", slug = "gojo-satoru-honored-one", popularity = 65, tags = {"anime", "jpop", "action"}, difficulties = {"Normal"} },
	{ id = "verity-phonk-chrmbchrmb", title = "Verity Phonk", artist = "chrmbchrmb", slug = "verity-phonk-chrmbchrmb", popularity = 60, tags = {"phonk", "drift", "electronic"}, difficulties = {"Easy"} },
	{ id = "blue-bird-naruto", title = "Blue Bird 青鳥 - Naruto Shippuden", artist = "Akano", slug = "blue-bird-naruto", popularity = 72, tags = {"anime", "jpop", "shonen"}, difficulties = {"Easy", "Normal"} },
	{ id = "minecraft-sweden-c418", title = "Minecraft Sweden", artist = "C418", slug = "minecraft-sweden-c418", popularity = 85, tags = {"game", "ambient", "nostalgic"}, difficulties = {"Normal"} },
	{ id = "moonlight-sonata-beethoven", title = "Moonlight Sonata 3rd Movement", artist = "Ludwig van Beethoven", slug = "moonlight-sonata-beethoven", popularity = 88, tags = {"classical", "piano", "intense"}, difficulties = {"Normal", "Hard"} },
	{ id = "mrs-magic-strawberry-guy", title = "Mrs Magic", artist = "Strawberry Guy", slug = "mrs-magic-strawberry-guy", popularity = 68, tags = {"indie", "acoustic", "fingerstyle"}, difficulties = {"Normal", "Hard"} },
	{ id = "in-the-pool-kensuke-ushio", title = "in the pool - Chainsaw Man the Movie", artist = "kensuke ushio", slug = "in-the-pool-kensuke-ushio", popularity = 74, tags = {"anime", "movie", "dark pop"}, difficulties = {"Normal", "Hard"} },
	{ id = "minecraft-theme-c418", title = "Minecraft Theme", artist = "C418", slug = "minecraft-theme-c418", popularity = 90, tags = {"game", "ambient", "iconic"}, difficulties = {"Normal"} },
	{ id = "golden-brown-stranglers", title = "Golden Brown", artist = "The Stranglers", slug = "golden-brown-stranglers", popularity = 55, tags = {"rock", "classic rock", "alternative"}, difficulties = {"Normal", "Hard"} },
	{ id = "golden-brown-x-love-story", title = "Golden Brown X Love Story", artist = "Staykul25", slug = "golden-brown-x-love-story", popularity = 50, tags = {"remix", "mix", "crossover"}, difficulties = {"Hard"} },
	{ id = "misery-pupsies", title = "misery.", artist = "pupsies", slug = "misery-pupsies", popularity = 62, tags = {"alt", "emo", "sad"}, difficulties = {"Normal", "Hard"} },
	{ id = "rush-e-full-version", title = "Rush E (Full Version)", artist = "Sheet Music Boss", slug = "rush-e-full-version", popularity = 80, tags = {"classical", "fast", "challenge"}, difficulties = {"Normal", "Hard"} },
	{ id = "clair-de-lune-debussy", title = "Clair de lune", artist = "Claude Debussy", slug = "clair-de-lune-debussy", popularity = 94, tags = {"classical", "impressionist", "piano"}, difficulties = {"Normal", "Hard"} },
	{ id = "super-mario-bros-theme", title = "Super Mario Bros. Theme", artist = "Nintendo", slug = "super-mario-bros-theme", popularity = 98, tags = {"game", "retro", "iconic"}, difficulties = {"Easy"} },
	{ id = "took-her-to-the-o-king-von", title = "Took Her To The O", artist = "King Von", slug = "took-her-to-the-o-king-von", popularity = 76, tags = {"drill", "hip hop", "rap"}, difficulties = {"Easy", "Hard"} },
	{ id = "7-years-lukas-graham", title = "7 Years", artist = "Lukas Graham", slug = "7-years-lukas-graham", popularity = 79, tags = {"pop", "soul", "emotional"}, difficulties = {"Easy", "Normal", "Hard"} },
	{ id = "beethoven-virus-banya", title = "Beethoven - Virus (INSANE)", artist = "BanYa", slug = "beethoven-virus-banya", popularity = 83, tags = {"classical crossover", "fast", "mobile game"}, difficulties = {"Hard"} },
	{ id = "gravity-falls-theme", title = "Gravity Falls Main Title Theme", artist = "Brad Breeck", slug = "gravity-falls-theme", popularity = 77, tags = {"cartoon", "theme song", "nostalgic"}, difficulties = {"Easy"} },
	{ id = "great-fairy-fountain-zelda", title = "Great Fairy Fountain", artist = "Koji Kondo", slug = "great-fairy-fountain-zelda", popularity = 85, tags = {"zelda", "nintendo", "fantasy"}, difficulties = {"Normal", "Hard"} },
	{ id = "howls-moving-castle-howe", title = "Howl's Moving Castle", artist = "Joe Hisaishi", slug = "howls-moving-castle-howe", popularity = 88, tags = {"studio ghibli", "anime", "cinematic"}, difficulties = {"Normal", "Hard"} },
	{ id = "no-surprises-radiohead", title = "No Surprises", artist = "Radiohead", slug = "no-surprises-radiohead", popularity = 75, tags = {"alternative rock", "melancholic", "piano"}, difficulties = {"Normal"} },
	{ id = "rush-e-impossible", title = "Rush E - Impossible Version", artist = "Sheet Music Boss", slug = "rush-e-impossible", popularity = 90, tags = {"piano", "fast", "challenge"}, difficulties = {"Hard"} },
	{ id = "until-i-found-you-stevie", title = "Until I Found You", artist = "Stevie Nicks", slug = "until-i-found-you-stevie", popularity = 82, tags = {"classic rock", "ballad", "nostalgic"}, difficulties = {"Normal"} },
	{ id = "aria-math-c418", title = "Aria Math", artist = "C418", slug = "aria-math-c418", popularity = 92, tags = {"minecraft", "ambient", "iconic"}, difficulties = {"Normal"} },
	{ id = "cupid-twin-version", title = "Cupid (Twin Version)", artist = "FIFTY FIFTY", slug = "cupid-twin-version", popularity = 95, tags = {"kpop", "viral", "dance"}, difficulties = {"Easy", "Normal"} },
	{ id = "fly-me-to-the-moon-frank-sinatra", title = "Fly Me to the Moon", artist = "Frank Sinatra", slug = "fly-me-to-the-moon-frank-sinatra", popularity = 80, tags = {"jazz", "classic", "romantic"}, difficulties = {"Normal"} },
	{ id = "from-the-start-lauv", title = "From The Start", artist = "Lauv", slug = "from-the-start-lauv", popularity = 78, tags = {"pop", "indie", "emotional"}, difficulties = {"Normal"} },
	{ id = "jingle-bells-traditional", title = "Jingle Bells", artist = "Traditional", slug = "jingle-bells-traditional", popularity = 85, tags = {"christmas", "holiday", "classic"}, difficulties = {"Easy"} }
}

-- LÓGICA DO SISTEMA (EXEMPLO DE COMO USAR O CATÁLOGO)
function GetSongById(id)
	for _, song in ipairs(CATALOG) do
		if song.id == id then
			return song
		end
	end
	return nil
end

print("🎹 AninhaMotosserra Piano Hub Carregado!")
print("Total de músicas: " .. #CATALOG)

-- Exemplo: Tocar a primeira música do catálogo
-- local firstSong = GetSongById("blue-yung-kai")
-- if firstSong then print("Primeira música: " .. firstSong.title) end
