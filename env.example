import {
  ActionRowBuilder,
  ButtonBuilder,
  ButtonStyle,
  ChannelType,
  Client,
  EmbedBuilder,
  GatewayIntentBits,
  ModalBuilder,
  PermissionFlagsBits,
  REST,
  Routes,
  SlashCommandBuilder,
  TextInputBuilder,
  TextInputStyle,
} from 'discord.js';

const token = process.env.DISCORD_BOT_TOKEN;
if (!token) {
  console.error('DISCORD_BOT_TOKEN is not set');
  process.exit(1);
}

const TIER_TEST_CATEGORY_ID = '1506476170512826508';
const TESTER_APP_CATEGORY_ID = '1497455686689230951';
const STAFF_ROLE_ID = '1457637235875905708';

const client = new Client({
  intents: [GatewayIntentBits.Guilds, GatewayIntentBits.GuildMessages],
});

client.once('ready', async () => {
  console.log(`Logged in as ${client.user?.tag}`);

  const commands = [
    new SlashCommandBuilder()
      .setName('setup')
      .setDescription('Post the Tier Test ticket panel in this channel')
      .setDefaultMemberPermissions(PermissionFlagsBits.Administrator)
      .toJSON(),
    new SlashCommandBuilder()
      .setName('testerticket')
      .setDescription('Post the Apply for Tier Tester panel in this channel')
      .setDefaultMemberPermissions(PermissionFlagsBits.Administrator)
      .toJSON(),
  ];

  const rest = new REST().setToken(token!);
  try {
    await rest.put(Routes.applicationCommands(client.user!.id), {
      body: commands,
    });
    console.log('Global slash commands registered (may take up to 1 hour to appear)');
  } catch (err) {
    console.error('Failed to register commands:', err);
  }
});

client.on('interactionCreate', async (interaction) => {
  // ─── /setup ───────────────────────────────────────────────────────────────
  if (interaction.isChatInputCommand() && interaction.commandName === 'setup') {
    const embed = new EmbedBuilder()
      .setTitle('Request Test')
      .setDescription(
        'By clicking "Tier Test", a ticket will be opened for you. Then you will be Tier Tested in Bedfight by High Ranked players in Zeqa.'
      )
      .setColor(0x5865f2);

    const button = new ButtonBuilder()
      .setCustomId('tier_test')
      .setLabel('Tier Test')
      .setStyle(ButtonStyle.Primary);

    const row = new ActionRowBuilder<ButtonBuilder>().addComponents(button);

    await interaction.reply({ embeds: [embed], components: [row] });
    return;
  }

  // ─── /testerticket ────────────────────────────────────────────────────────
  if (interaction.isChatInputCommand() && interaction.commandName === 'testerticket') {
    const embed = new EmbedBuilder()
      .setTitle('Apply for Tier Tester')
      .setDescription(
        'Click "Apply For Tester" if you want to become a Tier Tester for Bedfight. **This is only for Zeqa Server**'
      )
      .setColor(0x57f287)
      .setFooter({ text: '🎫  TicketTool.xyz - Ticketing without clutter' });

    const button = new ButtonBuilder()
      .setCustomId('apply_tester')
      .setLabel('Apply for Tester')
      .setStyle(ButtonStyle.Success);

    const row = new ActionRowBuilder<ButtonBuilder>().addComponents(button);

    await interaction.reply({ embeds: [embed], components: [row] });
    return;
  }

  // ─── Tier Test button ─────────────────────────────────────────────────────
  if (interaction.isButton() && interaction.customId === 'tier_test') {
    const modal = new ModalBuilder()
      .setCustomId('tier_test_modal')
      .setTitle('Tier Test Application');

    const regionInput = new TextInputBuilder()
      .setCustomId('region')
      .setLabel('Region?')
      .setStyle(TextInputStyle.Short)
      .setPlaceholder('AS / EU / SA / AU / NA')
      .setRequired(true);

    const ignInput = new TextInputBuilder()
      .setCustomId('ign')
      .setLabel('IGN')
      .setStyle(TextInputStyle.Short)
      .setPlaceholder('Enter your in game name')
      .setRequired(true);

    const timeInput = new TextInputBuilder()
      .setCustomId('time_field')
      .setLabel('Time?')
      .setStyle(TextInputStyle.Short)
      .setPlaceholder('Enter the time when you want to get tested')
      .setRequired(true);

    modal.addComponents(
      new ActionRowBuilder<TextInputBuilder>().addComponents(regionInput),
      new ActionRowBuilder<TextInputBuilder>().addComponents(ignInput),
      new ActionRowBuilder<TextInputBuilder>().addComponents(timeInput)
    );

    await interaction.showModal(modal);
    return;
  }

  // ─── Apply for Tester button ──────────────────────────────────────────────
  if (interaction.isButton() && interaction.customId === 'apply_tester') {
    const modal = new ModalBuilder()
      .setCustomId('tester_app_modal')
      .setTitle('Tier Tester Application');

    const ignInput = new TextInputBuilder()
      .setCustomId('ign')
      .setLabel('IGN?')
      .setStyle(TextInputStyle.Short)
      .setPlaceholder('Enter your in game name')
      .setRequired(true);

    const regionInput = new TextInputBuilder()
      .setCustomId('region')
      .setLabel('Region')
      .setStyle(TextInputStyle.Short)
      .setPlaceholder('AS / AU / EU / SA / NA')
      .setRequired(true);

    const tierInput = new TextInputBuilder()
      .setCustomId('tier')
      .setLabel('What is your tier in bedfight?')
      .setStyle(TextInputStyle.Short)
      .setPlaceholder('Enter your current tier in bedfight')
      .setRequired(true);

    modal.addComponents(
      new ActionRowBuilder<TextInputBuilder>().addComponents(ignInput),
      new ActionRowBuilder<TextInputBuilder>().addComponents(regionInput),
      new ActionRowBuilder<TextInputBuilder>().addComponents(tierInput)
    );

    await interaction.showModal(modal);
    return;
  }

  // ─── Close Ticket button ──────────────────────────────────────────────────
  if (interaction.isButton() && interaction.customId === 'close_ticket') {
    const channel = interaction.channel;
    if (!channel || !channel.isTextBased() || channel.isDMBased()) {
      await interaction.reply({ content: 'Cannot close this channel.', ephemeral: true });
      return;
    }
    await interaction.reply({ content: '🔒 Closing ticket in 3 seconds...' });
    setTimeout(async () => {
      try {
        await channel.delete('Ticket closed');
      } catch (err) {
        console.error('Failed to delete channel:', err);
      }
    }, 3000);
    return;
  }

  // ─── Tier Test modal submit ────────────────────────────────────────────────
  if (interaction.isModalSubmit() && interaction.customId === 'tier_test_modal') {
    await interaction.deferReply({ ephemeral: true });

    const region = interaction.fields.getTextInputValue('region');
    const ign = interaction.fields.getTextInputValue('ign');
    const time = interaction.fields.getTextInputValue('time_field');
    const user = interaction.user;
    const guild = interaction.guild;

    if (!guild) {
      await interaction.editReply('This can only be used inside a server.');
      return;
    }

    try {
      const channel = await guild.channels.create({
        name: `ticket-${user.username.toLowerCase().replace(/[^a-z0-9-]/g, '')}`,
        type: ChannelType.GuildText,
        parent: TIER_TEST_CATEGORY_ID,
        permissionOverwrites: [
          { id: guild.id, deny: [PermissionFlagsBits.ViewChannel] },
          {
            id: user.id,
            allow: [
              PermissionFlagsBits.ViewChannel,
              PermissionFlagsBits.SendMessages,
              PermissionFlagsBits.ReadMessageHistory,
            ],
          },
          {
            id: STAFF_ROLE_ID,
            allow: [
              PermissionFlagsBits.ViewChannel,
              PermissionFlagsBits.SendMessages,
              PermissionFlagsBits.ReadMessageHistory,
            ],
          },
        ],
      });

      const embed = new EmbedBuilder()
        .setTitle('Tier Test Ticket')
        .setColor(0x5865f2)
        .addFields(
          { name: 'Region', value: region, inline: true },
          { name: 'IGN', value: ign, inline: true },
          { name: 'Time', value: time, inline: true }
        )
        .setFooter({ text: `Opened by ${user.tag}` })
        .setTimestamp();

      const closeRow = new ActionRowBuilder<ButtonBuilder>().addComponents(
        new ButtonBuilder()
          .setCustomId('close_ticket')
          .setLabel('🔒 Close Ticket')
          .setStyle(ButtonStyle.Danger)
      );

      await channel.send({
        content: `Welcome <@${user.id}> Please wait for a <@&${STAFF_ROLE_ID}> TO reply`,
        embeds: [embed],
        components: [closeRow],
      });

      await interaction.editReply(`Your ticket has been created: <#${channel.id}>`);
    } catch (err) {
      console.error('Failed to create ticket channel:', err);
      await interaction.editReply(
        'Failed to create your ticket. Make sure the bot has permission to manage channels in that category.'
      );
    }
    return;
  }

  // ─── Tester Application modal submit ─────────────────────────────────────
  if (interaction.isModalSubmit() && interaction.customId === 'tester_app_modal') {
    await interaction.deferReply({ ephemeral: true });

    const ign = interaction.fields.getTextInputValue('ign');
    const region = interaction.fields.getTextInputValue('region');
    const tier = interaction.fields.getTextInputValue('tier');
    const user = interaction.user;
    const guild = interaction.guild;

    if (!guild) {
      await interaction.editReply('This can only be used inside a server.');
      return;
    }

    try {
      const channel = await guild.channels.create({
        name: `tester-${user.username.toLowerCase().replace(/[^a-z0-9-]/g, '')}`,
        type: ChannelType.GuildText,
        parent: TESTER_APP_CATEGORY_ID,
        permissionOverwrites: [
          { id: guild.id, deny: [PermissionFlagsBits.ViewChannel] },
          {
            id: user.id,
            allow: [
              PermissionFlagsBits.ViewChannel,
              PermissionFlagsBits.SendMessages,
              PermissionFlagsBits.ReadMessageHistory,
            ],
          },
          {
            id: STAFF_ROLE_ID,
            allow: [
              PermissionFlagsBits.ViewChannel,
              PermissionFlagsBits.SendMessages,
              PermissionFlagsBits.ReadMessageHistory,
            ],
          },
        ],
      });

      const embed = new EmbedBuilder()
        .setTitle('Tier Tester Application')
        .setColor(0x57f287)
        .addFields(
          { name: 'IGN', value: ign, inline: true },
          { name: 'Region', value: region, inline: true },
          { name: 'Current Tier', value: tier, inline: true }
        )
        .setFooter({ text: `Applied by ${user.tag}` })
        .setTimestamp();

      const closeRow = new ActionRowBuilder<ButtonBuilder>().addComponents(
        new ButtonBuilder()
          .setCustomId('close_ticket')
          .setLabel('🔒 Close Ticket')
          .setStyle(ButtonStyle.Danger)
      );

      await channel.send({
        content: `Welcome <@${user.id}> Please wait for a staff to review your application`,
        embeds: [embed],
        components: [closeRow],
      });

      await interaction.editReply(`Your application has been submitted: <#${channel.id}>`);
    } catch (err) {
      console.error('Failed to create tester application channel:', err);
      await interaction.editReply(
        'Failed to submit your application. Make sure the bot has permission to manage channels in that category.'
      );
    }
    return;
  }
});

client.login(token);
